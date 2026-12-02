# K-Track — Sequence Diagrams

Three sequence diagrams that together cover the whole system and every
boundary between **hardware**, **backend** and **frontend**:

| # | Diagram | What it shows |
|---|---------|---------------|
| 1 | [Device onboarding & authentication](#1-device-onboarding--authentication) | Admin logs in, registers a tracker + customer, the tracker is provisioned over serial, boots and makes its first authenticated post |
| 2 | [Live telemetry & alerts (end to end)](#2-live-telemetry--alerts-end-to-end) | Sensor → crash confirmation → flash buffer → HTTPS → PostGIS → geofence check → WebSocket push → live map / crash toast, incl. offline store-and-forward |
| 3 | [OTA firmware update](#3-ota-firmware-update) | Admin uploads a `.bin` → tracker checks the manifest → ranged download → SHA-256 verify → reboot on trial → accept or roll back |

**Components (same names in all three diagrams)**

| Layer | Component | Code |
|-------|-----------|------|
| Hardware | MPU6050 (I2C, 100 Hz on core 0) | `final_firmware.ino` → `imuTask` |
| Hardware | ESP32 firmware (main loop, NVS, LittleFS buffer, OTA slots) | `final_firmware.ino` |
| Hardware | SIMCom A7608E-H (LTE + GNSS, HTTPS client in the modem) | AT commands over UART2 |
| Backend (Render) | `tracker-api.js`: plain HTTP behind Render's TLS edge, the only thing the tracker talks to | `backend/tracker-api.js` |
| Frontend (Vercel) | Next.js dashboard pages (browser) + API routes | `app/dashboard/*`, `app/api/*`, `lib/realtime.ts` |
| Data | Neon PostgreSQL + PostGIS, shared by both services | `prisma/schema.prisma`, `prisma/sql/*` |

> The diagrams are written in Mermaid. They render directly on GitHub, in VS
> Code (Markdown Preview Mermaid Support) and at <https://mermaid.live>, where
> each can be exported as PNG/SVG for the report.
>
> Exported images are in [`docs/diagrams/`](diagrams/). Use the **SVG**
> files for the report: they are vector, so they stay sharp at any zoom or
> print size (PNG copies are kept as a fallback):
> [1 – onboarding & auth](diagrams/1-device-onboarding-auth.svg) ·
> [2 – live telemetry & alerts](diagrams/2-live-telemetry-alerts.svg) ·
> [3 – OTA update](diagrams/3-ota-firmware-update.svg)

---

## 1. Device onboarding & authentication

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    actor Tech as Technician
    actor Cust as Customer

    box rgba(255,170,0,0.12) Hardware - tracker
        participant ESP as ESP32 firmware
        participant MDM as A7608E-H modem
    end
    box rgba(0,140,255,0.12) Frontend - Vercel
        participant UI as Next.js dashboard (browser)
        participant API as Next.js API routes
    end
    box rgba(0,190,90,0.12) Backend - Render
        participant BE as tracker-api.js
    end
    box rgba(150,150,150,0.15) Data
        participant DB as Neon PostgreSQL + PostGIS
    end

    rect rgba(0,140,255,0.06)
    Note over Admin,DB: A. Admin signs in
    Admin->>UI: email + password on login page
    UI->>API: POST /api/auth/login
    API->>DB: SELECT user WHERE email
    DB-->>API: user row (password_hash)
    API->>API: bcrypt.compare(password, hash)
    API-->>UI: 200 + httpOnly "token" cookie (JWT, 1 h)
    Note over UI: middleware.ts redirects to / when /dashboard/* has no cookie
    end

    rect rgba(0,140,255,0.06)
    Note over Admin,DB: B. Admin registers the tracker and its customer
    Admin->>UI: Devices page - trackerId, secret token (32+ chars), vehicle, customer (new or existing)
    UI->>API: POST /api/trackers
    API->>API: getSession() - must be admin (else 403)
    API->>API: zod validation, bcrypt-hash device token and customer password
    API->>DB: BEGIN - INSERT users (new customer) + INSERT trackers (status ACTIVE, secret_token_hash) - COMMIT
    DB-->>API: tracker + user
    API-->>UI: 201 Device registered
    Admin-->>Cust: shares the generated login password
    end

    rect rgba(255,170,0,0.06)
    Note over Tech,MDM: C. One-time provisioning over USB serial (115200 baud)
    Tech->>ESP: provision TRK-0001 [auth_token]
    ESP->>ESP: validate id and token characters, credsSave() to NVS
    ESP-->>Tech: saved to NVS - sending as TRK-0001
    Note over ESP: NVS is not touched by OTA, so the identity survives every firmware update
    end

    rect rgba(255,170,0,0.06)
    Note over ESP,MDM: D. Boot and start-up checks
    ESP->>ESP: credsLoad(), mount LittleFS buffer, start MPU task, load calibration from NVS
    ESP->>MDM: AT, AT+IPR, AT+CPIN?, AT+CEREG? / AT+CGREG?
    ESP->>MDM: AT+CGDCONT=1,"IP","jazz" + AT+CGACT=1,1 (mobile data)
    ESP->>MDM: AT+CSSLCFG (TLS 1.2+, SNI) and AT+CGNSSPWR=1 (GNSS on)
    MDM-->>ESP: OK / IP address / +CGNSSPWR: READY!
    ESP->>ESP: otaConfirmOrRollback(checksOk)
    end

    rect rgba(0,190,90,0.06)
    Note over ESP,DB: E. First authenticated post
    ESP->>MDM: AT+HTTPINIT, HTTPPARA URL, USERDATA "Authorization: Bearer token", HTTPDATA json
    MDM->>BE: HTTPS POST /api/tracker-data (TLS terminated at Render edge)
    BE->>DB: SELECT tracker WHERE tracker_id = device_id
    DB-->>BE: secret_token_hash, status, last position
    BE->>BE: bcrypt.compare(token, hash) - cached digest for later posts
    alt unknown device or wrong token
        BE-->>MDM: 401 unknown device or invalid token
    else tracker suspended
        BE-->>MDM: 403 tracker is suspended
    else valid and ACTIVE
        BE->>DB: UPDATE trackers SET last_received_at, INSERT location_points
        BE-->>MDM: 201 stored
    end
    MDM-->>ESP: +HTTPACTION: 1,status,len
    end

    rect rgba(0,140,255,0.06)
    Note over Cust,DB: F. Customer sees only their own vehicles
    Cust->>UI: login (same flow as A)
    UI->>API: GET /api/trackers (cookie)
    API->>DB: listTrackers(session) - owned + shared-with-me only
    DB-->>API: trackers with last position
    API-->>UI: tracker list (online / offline / suspended)
    end
```

---

## 2. Live telemetry & alerts (end to end)

```mermaid
sequenceDiagram
    autonumber
    actor User as Fleet owner / Admin

    box rgba(255,170,0,0.12) Hardware - tracker
        participant IMU as MPU6050 (core 0, 100 Hz)
        participant ESP as ESP32 firmware (main loop)
        participant FS as LittleFS buffer (/kbuf)
        participant MDM as A7608E-H (LTE + GNSS)
    end
    box rgba(0,190,90,0.12) Backend - Render
        participant BE as tracker-api.js
    end
    box rgba(150,150,150,0.15) Data
        participant DB as Neon PostgreSQL + PostGIS
    end
    box rgba(0,140,255,0.12) Frontend - Vercel
        participant API as Next.js API routes
        participant UI as Dashboard (map, alerts, toast)
    end

    rect rgba(0,140,255,0.06)
    Note over User,UI: A. Dashboard opens one shared live connection
    User->>UI: opens /dashboard or /dashboard/map
    UI->>API: GET /api/trackers (initial list and positions)
    API->>DB: listTrackers(session)
    DB-->>API: trackers
    API-->>UI: tracker list
    UI->>API: GET /api/realtime (login cookie)
    API-->>UI: wss url of Render + ticket (JWT, purpose realtime, 2 min)
    UI->>BE: WebSocket /ws?token=ticket (Origin checked against FRONTEND_ORIGIN)
    BE->>BE: jwt.verify(ticket), purpose must be realtime
    BE->>DB: owned trackers + tracker_shares for this user
    BE-->>UI: {"type":"ready"}
    Note over BE,UI: ping every 25 s, visibility re-read every 60 s, browser reconnects with backoff 2 s to 30 s
    end

    rect rgba(255,170,0,0.06)
    Note over IMU,MDM: B. Sensing on the tracker
    loop every 10 ms (core 0)
        IMU->>ESP: accel + gyro sample, impact = abs(|a| - 1 g)
    end
    loop every 3 s (main loop, core 1)
        ESP->>MDM: AT+CGNSSINFO, AT+CSQ, AT+CEREG?, AT+CGPADDR
        MDM-->>ESP: lat, lon, speed, UTC time, signal, IP
        ESP->>ESP: telemetryMakeRecord() - skipped without a fix newer than the last one
        ESP->>FS: bufferPush(JSON line) {latitude, longitude, speed, crash:false, recorded_at}
    end
    end

    opt impact over 2.5 g for 2+ samples in a row
        IMU->>ESP: imuTakeImpact(peak g)
        ESP->>ESP: crashStart() - watch GPS speed for up to 10 s
        loop every 1 s during the window
            ESP->>MDM: AT+CGNSSINFO
            MDM-->>ESP: speed
        end
        alt speed below 5 km/h (vehicle stopped)
            ESP->>FS: bufferPush(record with crash:true, peak_g)
        else still moving or no speed reading
            ESP->>ESP: ignored (pothole or bump)
        end
    end

    rect rgba(0,190,90,0.06)
    Note over ESP,UI: C. Store-and-forward delivery, oldest record first, 1 record per request
    ESP->>FS: bufferPeekOldest()
    FS-->>ESP: oldest JSON line
    ESP->>MDM: HTTPINIT + Bearer token + HTTPDATA {"device_id":"TRK-0001", ...}
    MDM->>BE: HTTPS POST /api/tracker-data
    BE->>DB: SELECT tracker, verify token (cached bcrypt), check ACTIVE
    BE->>DB: UPDATE trackers SET last_received_at
    BE->>DB: INSERT location_points (PostGIS point) ON CONFLICT (tracker_id, recorded_at) DO NOTHING

    alt duplicate (reply was lost and record re-sent)
        BE-->>MDM: 200 stored:false duplicate
    else new record
        opt crash:true
            BE->>DB: INSERT alerts (type crash, location)
            BE-->>UI: WS {"type":"alert","alertType":"crash"} - owner and admin only
            UI->>API: GET /api/alerts (vehicle name, user's alert setting)
            API->>DB: SELECT alerts
            DB-->>API: alert
            API-->>UI: alert details
            UI-->>User: red crash toast, View -> Alerts page
        end
        opt newest record for this tracker (not old backlog)
            BE->>DB: UPDATE trackers SET last_latitude, last_longitude, last_speed, last_recorded_at
            BE-->>UI: WS {"type":"position", lat, lng, speed} - owner, admin and invited viewers
            UI-->>User: marker moves on the live map, status online
            BE->>DB: ST_Covers(geofence.area, previous point) vs (new point)
            opt edge of a geofence crossed (enter / exit enabled)
                BE->>DB: INSERT alerts (type geofence, "Entered X" / "Left X")
                BE-->>UI: WS {"type":"alert","alertType":"geofence"}
                UI-->>User: alert shown on Alerts page and map
            end
        end
        BE-->>MDM: 201 stored
    end
    MDM-->>ESP: +HTTPACTION: 1,201
    ESP->>FS: bufferPopOldest() - removed only after 2xx (400 = dropped)
    end

    rect rgba(255,80,80,0.07)
    Note over ESP,BE: D. Backend or network unreachable
    alt send fails (timeout, 5xx, no IP)
        MDM--xBE: no reply / error
        ESP->>ESP: linkMarkFailure() - record stays in flash
        ESP->>ESP: retry every 10 s, record a point every 30 s instead of 3 s
        opt buffer full (about 1 MB, 8,800 records) and still offline
            ESP->>ESP: deep sleep 60 s, then reboot and try again
        end
    else link back
        ESP->>BE: drains backlog, up to 3 records per loop pass
        Note over BE: older records are stored but never replace the live position
    end
    end

    rect rgba(0,140,255,0.06)
    Note over API,UI: E. Background refresh (things that are not pushed, e.g. a tracker going offline)
    loop every 15 s with WebSocket open (every 5 s if it is down)
        UI->>API: GET /api/trackers
        API->>DB: listTrackers(session)
        DB-->>API: trackers
        API-->>UI: fresh list and status
    end
    end
```

---

## 3. OTA firmware update

```mermaid
sequenceDiagram
    autonumber
    actor Admin

    box rgba(0,140,255,0.12) Frontend - Vercel
        participant UI as Dashboard Firmware page
        participant API as Next.js API /api/firmware
    end
    box rgba(150,150,150,0.15) Data
        participant DB as Neon (firmware_releases)
    end
    box rgba(0,190,90,0.12) Backend - Render
        participant BE as tracker-api.js
    end
    box rgba(255,170,0,0.12) Hardware - tracker
        participant MDM as A7608E-H modem
        participant ESP as ESP32 firmware
        participant SLOT as Spare OTA slot (app0 / app1)
    end

    rect rgba(0,140,255,0.06)
    Note over Admin,DB: A. Admin publishes a release
    Admin->>UI: chooses sketch.ino.bin, version 5.0.1
    UI->>API: POST /api/firmware?version=5.0.1 (raw .bin body)
    API->>API: admin only, version is x.y.z, size 1,200 KB or less, first byte 0xE9
    API->>API: version string must be inside the image (FW_VERSION), else 422
    API->>API: sha256(image)
    API->>DB: UPSERT firmware_releases (version, filename, size, sha256, data)
    DB-->>API: ok
    API-->>UI: 200 version, size, sha256
    end

    rect rgba(0,190,90,0.06)
    Note over ESP,BE: B. Tracker checks for an update (right after boot, then every 1 min)
    ESP->>MDM: HTTPINIT, URL, Bearer token
    MDM->>BE: HTTPS GET /api/firmware/latest
    BE->>DB: SELECT secret_token_hash FROM trackers WHERE status ACTIVE
    BE->>BE: token matches one active tracker (else 401)
    BE->>DB: SELECT version, filename, size, sha256 FROM firmware_releases
    BE->>BE: pick the highest version
    BE-->>MDM: 200 {"version","url","size","sha256"} with explicit Content-Length
    MDM-->>ESP: AT+HTTPREAD manifest
    ESP->>ESP: otaIsNewer(server, FW_VERSION)?
    end

    alt not newer
        ESP->>ESP: up to date - check again in 1 min
    else newer but unsafe (moving, weak signal, crash check running)
        ESP->>ESP: postponed until parked (under 3 km/h, signal 10+)
    else newer and safe
        rect rgba(255,170,0,0.06)
        Note over ESP,SLOT: C. Ranged download into the spare slot
        ESP->>SLOT: Update.begin(size) - image must fit the slot
        loop each range until size bytes received (retried per range)
            ESP->>MDM: HTTPINIT + "Authorization: Bearer token" + "Range: bytes=a-b"
            MDM->>BE: HTTPS GET /firmware/firmware-5.0.1.bin
            BE->>DB: substring(data FROM a FOR len)
            DB-->>BE: bytes
            BE-->>MDM: 206 Partial Content, Content-Range a-b/total
            MDM-->>ESP: AT+HTTPREAD in 1 KB chunks
            ESP->>SLOT: Update.write(range)
            ESP->>ESP: sha256 update
        end
        ESP->>ESP: compare SHA-256 with the manifest
        alt mismatch or download failed
            ESP->>SLOT: Update.abort() - old firmware keeps running
        else verified
            ESP->>SLOT: Update.end(true) - boot this slot next (pending verify)
            ESP->>ESP: ESP.restart()
        end
        end

        rect rgba(255,80,80,0.07)
        Note over ESP,SLOT: D. New firmware boots on trial
        ESP->>ESP: setup() - start-up checks (MPU, modem, SIM critical)
        ESP->>MDM: AT, AT+CPIN?, network, data, GNSS
        MDM-->>ESP: results
        alt critical checks failed
            ESP->>SLOT: esp_ota_mark_app_invalid_rollback_and_reboot()
            Note over ESP: bootloader returns to the previous firmware
        else checks passed
            ESP->>SLOT: esp_ota_mark_app_valid_cancel_rollback()
            Note over ESP: update ACCEPTED - NVS identity (device id + token) unchanged
            ESP->>BE: telemetry resumes (diagram 2), next manifest check says up to date
        end
        end
    end
```

---

### Notes on the integration boundaries

- **Hardware ↔ Backend**: the tracker only talks HTTPS to Render (`ktrack-backend.onrender.com`). TLS runs inside the modem (`AT+CSSLCFG`); Render terminates TLS and forwards plain HTTP to `tracker-api.js`. The device token is sent as `Authorization: Bearer …` and is checked against a bcrypt hash.
- **Backend ↔ Frontend**: they never call each other over HTTP. They share the Neon database, and the backend pushes live events over a WebSocket. Vercel's `/api/realtime` issues a 2-minute ticket signed with the shared `JWT_SECRET`, because the login cookie is not sent to Render's domain.
- **Frontend ↔ Hardware**: there is no direct link. The admin registers trackers and uploads firmware on the dashboard; both reach the tracker only through the database and the backend.
