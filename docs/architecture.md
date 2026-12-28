# Architecture

Firmware layout: vendored [umurmur](https://github.com/umurmur/umurmur) (`third_party/umurmur`, pinned **v0.6.0** @ `e8c9f64`), ESP-specific patches applied at CMake configure time, and thin shims in `components/umurmur` plus application services in `main/`, all built on **ESP-IDF v6.1** (FreeRTOS, lwIP, mbedTLS 4, protobuf-c, NVS).

## Layering and build

At configure time, `components/umurmur/CMakeLists.txt` runs `scripts/apply-umurmur-patches.sh` (resets the submodule, applies `patches/*.patch` in order) and `scripts/umurmur-version.sh` (feeds `UMURMUR_VERSION` into the build). Upstream `src/main.c`, `src/conf.c`, and `src/log.c` are **not** compiled; `umurmur_task.c`, `conf_esp.c`, and `log_esp.c` replace them. `include_override/` is prepended on the include path (`poll.h`, stub `sharedmemory.h`, and `sharedmemory_force.h` for compile-time no-ops).

```mermaid
flowchart TB
  subgraph app["main/ — ESP services"]
    direction LR
    am["app_main.c<br/>app_main()"]
    nvs["nvs_config.c"]
    wifi["wifi_net.c"]
    http["config_http.c<br/>captive portal"]
    cert["cert_gen.c"]
    heap["heap_log.c"]
  end

  subgraph comp["components/umurmur — shims"]
    direction LR
    task["umurmur_task.c<br/>replaces src/main.c"]
    cesp["conf_esp.c<br/>replaces src/conf.c<br/>Kconfig + NVS values"]
    lesp["log_esp.c<br/>replaces src/log.c<br/>→ ESP_LOG*"]
    ovr["include_override/<br/>poll.h · sharedmemory.h<br/>sharedmemory_force.h"]
    cfgh["config.h<br/>USE_MBEDTLS · USE_MBEDTLS4"]
  end

  subgraph up["third_party/umurmur @ v0.6.0 (e8c9f64)"]
    direction LR
    src["server.c · client.c · messagehandler.c · messages.c<br/>channel.c · ban.c · crypt.c · voicetarget.c<br/>ssli_mbedtls4.c · Mumble.pb-c.c · …"]
  end

  patches["patches/0001–0008"] -->|"scripts/apply-umurmur-patches.sh<br/>at CMake configure"| src
  ver["scripts/umurmur-version.sh<br/>UMURMUR_VERSION = semver+sha.pN"] -.-> src

  app --> comp
  comp --> up
  up --> idf["ESP-IDF v6.1<br/>FreeRTOS · lwIP · mbedTLS 4 · protobuf-c · NVS"]
```

## Patch queue

Patches are applied in numeric order on every build (see `scripts/apply-umurmur-patches.sh`). Count is reflected in `UMURMUR_VERSION` as `.pN`.

| Patch | What it changes | Why on ESP32 |
|-------|-----------------|--------------|
| `0001-ssli-mbedtls4-pem-blob.patch` | `ssli_mbedtls4.c`: treat cert/key strings as in-memory PEM blobs when they start with `-----BEGIN` | TLS material comes from NVS, not a filesystem path |
| `0002-fix-uint32-printf-format.patch` | Several `src/*.c`: `PRIu32` / `<inttypes.h>` for `uint32_t` in logs | On Xtensa, `uint32_t` is `unsigned long`; `%u`/`%d` trip `-Wformat` |
| `0003-ssli-mbedtls4-handshake-strerror.patch` | `ssli_mbedtls4.c`: log handshake errors via `mbedtls_strerror` | Readable TLS failure diagnostics on-device |
| `0004-esp-heap-freed-and-tls-log.patch` | `client.c`: log `heap_caps_get_free_size` after `Client_free` | Heap visibility after client teardown (embedded debugging) |
| `0005-ssli-mbedtls-peer-close-notify.patch` | `ssli_mbedtls.c` + `ssli_mbedtls4.c`: map `MBEDTLS_ERR_SSL_PEER_CLOSE_NOTIFY` to `SSLI_ERROR_ZERO_RETURN` | IDF mbedTLS 4.1.0: immediate free on close_notify drained heap with other sessions alive |
| `0006-max-clients-includes-connecting.patch` | `messagehandler.c`: server-full check uses `Client_count() > MAX` | Connecting client is counted before Authenticate; old `>=` capped at `max_users − 1` |
| `0007-free-on-reject-and-cap-clients.patch` | `client.c`, `messagehandler.c`: Reject flush/grace, `POLLOUT` for `txMsgQueue`, handshake/overflow handling, `Mh_reject_server_full` | Clients must read `Reject` before disconnect; avoids empty TLS records and stuck handshakes under load |
| `0008-ssl-want-read-on-write-and-poll-janitor-order.patch` | `ssli_mbedtls4.c`, `server.c`: `WANT_READ` on write, lwIP `ENOMEM`/`ENOBUFS` → `WANT_WRITE`, `Client_janitor` before `Client_getfds` | Non-blocking TLS over lwIP; poll must not reference fds closed in the same tick |

## Boot and startup

Normal operation: NVS → STA Wi‑Fi → ensure TLS PEMs → copy secrets into `conf_esp` → FreeRTOS task runs upstream `Server_run()`. Missing/invalid STA credentials or STA failure falls back to SoftAP + HTTP captive portal (DNS sinkhole); saving config reboots into STA path.

```mermaid
flowchart TB
  boot(["app_main()"]) --> hl["heap_log_snapshot(boot)"]
  hl --> nvs["nvs_flash_init()<br/>nvs_config_load(): wifi_ssid, wifi_pass,<br/>password, admin_password, cert_pem, key_pem"]
  nvs --> wifi{"wifi_net_start()"}
  wifi -->|"try_sta() got IP"| sta["WIFI_NET_STA"]
  wifi -->|"no SSID or STA failed"| ap["start_softap()<br/>DHCP captive portal URI"]
  ap --> portal["config_http_run()<br/>/ · /save · 404 redirect · DNS sinkhole"]
  portal --> save["POST /save → NVS"]
  save --> rb["reboot_task() → esp_restart()"]
  rb -.-> boot
  wifi -->|"start_softap() failed"| fail(["WIFI_NET_FAIL — return"])
  sta --> certs{"umurmur_certs_ensure()"}
  certs -->|"no cert in NVS"| gen["generate ECDSA P-256<br/>self-signed PEM → NVS"]
  gen --> apply
  certs -->|"cert present"| apply["umurmur_conf_apply()<br/>passwords + PEM blobs → conf_esp"]
  apply --> task["xTaskCreate(umurmur_task)"]
  task --> tinit["umurmur_task():<br/>Log_init() · Conf_init()<br/>SSLi_init() · Chan_init() · Client_init() · Ban_init()"]
  tinit --> run["Server_run()"]
```

`WIFI_NET_AP_CONFIG` ends in `config_http_run()` (blocking loop); umurmur does not start until after a successful portal save and reboot.
