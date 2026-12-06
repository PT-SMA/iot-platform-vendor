# Traccar + Grafana monitoring for Teltonika FMB125

Traccar receives the data from the FMB125. Every position it decodes is also forwarded to a
time-series database, so it can be graphed in Grafana.

```
FMB125 ──TCP 5027──> traccar ──HTTP POST JSON──> telegraf ──> influxdb ──> grafana
                        │                       (:8186)       (:8086)      (:3000)
                        └──> mysql (Traccar's own database, unchanged)
```

| Service    | Purpose                                                          | Default address (port variable in `.env`)        |
|------------|------------------------------------------------------------------|--------------------------------------------------|
| `traccar`  | GPS server web UI / API                                          | `http://<server>:8082` (`TRACCAR_WEB_PORT`)      |
| `traccar`  | Device ports, the FMB125 uses the Teltonika port 5027            | `5000-5500` (`TRACCAR_DEVICE_PORTS`)             |
| `telegraf` | Receives positions from Traccar (`FORWARD_URL`) and writes them to InfluxDB | internal only (8186)                  |
| `influxdb` | InfluxDB 2, time-series storage (bucket `traccar`)               | `http://<server>:8086` (`INFLUX_PORT`)           |
| `grafana`  | Dashboards                                                       | `http://<server>:3000` (`GRAFANA_PORT`)          |
| `grafana-init` | Runs once at start: gives Grafana (user 472) its `data/grafana` folder, then exits | none               |

The published ports can be changed in `.env`, see [Changing ports](#changing-ports).

## Files

```
compose.yaml                                    all services
.env                                            ports, passwords / token (generated, keep private)
.env.example                                    template for .env
telegraf/telegraf.conf                          JSON -> InfluxDB mapping
grafana/provisioning/datasources/influxdb.yaml  InfluxDB datasource (auto-configured)
grafana/provisioning/dashboards/dashboards.yaml dashboard loader
grafana/dashboards/fmb125.json                  "Teltonika FMB125 Monitor" dashboard
data/                                           all stored data, created on the first start (not in git):
                                                mysql, traccar-logs, influxdb, influxdb-config, grafana
```

## Start

```sh
docker compose up -d
docker compose ps
```

The secrets in `.env` were generated randomly. To see the Grafana password:

```sh
grep GRAFANA_ADMIN_PASSWORD .env
```

Open `http://<server>:3000` (or your `GRAFANA_PORT`), log in as `admin` with that password. The **Teltonika FMB125 Monitor**
dashboard is the home page (also under *Dashboards > Traccar*). Pick the tracker in the
**Device** drop-down at the top.

> InfluxDB and Grafana read the user, password and token from `.env` only on their first start
> (empty `data/` folders). Changing `.env` later does not change existing accounts.

## Changing ports

The host side of every published port is set in `.env`:

| Variable               | Default     | Used for                                    |
|------------------------|-------------|---------------------------------------------|
| `TRACCAR_WEB_PORT`     | `8082`      | Traccar web UI / API                        |
| `TRACCAR_DEVICE_PORTS` | `5000-5500` | Traccar device ports (FMB125 / Teltonika = 5027) |
| `GRAFANA_PORT`         | `3000`      | Grafana                                     |
| `INFLUX_PORT`          | `8086`      | InfluxDB UI / API                           |

- A value is `PORT` or `IP:PORT`. For example, `INFLUX_PORT=127.0.0.1:8086` publishes InfluxDB only
  on this server.
- `TRACCAR_DEVICE_PORTS` maps onto the container ports 5000-5500, so it must be a range of the same
  size (501 ports). With `6000-6500` the Teltonika port becomes `6027`, so the FMB125 must then use 6027.
- Apply a change with `docker compose up -d`. Only the affected containers are recreated, and the data is kept.
- If a variable is missing from `.env`, the default from the table is used.

## FMB125 settings (Teltonika Configurator)

*GPRS > Server settings*: Domain = public IP/hostname of this server, Port = `5027`, Protocol = `TCP`.
If you changed `TRACCAR_DEVICE_PORTS`, use the matching host port (see [Changing ports](#changing-ports)).
The device must also exist in Traccar (Identifier = IMEI). Its Traccar name is what you see in Grafana.

Records the FMB125 buffered while it had no GSM connection are stored at their real time,
because the record timestamp from the device (`deviceTime`) is used.

## What is stored

Measurement `position`, one point per record:

- **tags**: `device` (Traccar device name), `uniqueId` (IMEI)
- **fields**: `latitude`, `longitude`, `altitude`, `speed` (knots), `speed_kmh`, `course`, `accuracy`,
  `valid` (GPS fix 0/1), plus **every attribute** Traccar decoded, e.g.
  `ignition`, `motion` (0/1), `power` (external V), `battery` (internal V), `sat`, `rssi` (0-5),
  `hdop`, `pdop`, `odometer`, `distance`, `totalDistance` (m), `event`, `io<id>` …

Booleans are stored as 0/1, all other numbers as floats.

## Dashboard

- Status: last report age, ignition, speed, external power, internal battery, satellites, GSM, odometer
- Route map (coloured by speed), speed graph, ignition / movement / GPS fix timeline
- External power and battery voltage, GPS quality (satellites + HDOP), GSM signal, altitude, distance per hour
- "All attributes (latest value)": every value the device sends, including IO elements without a panel
- "Fleet overview": latest status of all devices

### Adding a panel for another IO element

Find the attribute name in the "All attributes" table (e.g. `adc1`, `io9`, `fuel`), then in Grafana
*Add > Visualization* with this Flux query:

```flux
from(bucket: v.defaultBucket)
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r._measurement == "position" and r.device =~ /^${device:regex}$/)
  |> filter(fn: (r) => r._field == "adc1")
  |> aggregateWindow(every: v.windowPeriod, fn: mean, createEmpty: false)
  |> keep(columns: ["_time", "_value"])
```

The dashboard is provisioned from `grafana/dashboards/fmb125.json`. UI edits can be saved, but they are
replaced when that file changes. To keep them, use *Export > Export as JSON* and save the JSON over the file.

## Checking that data flows

1. Send a test position straight to Telegraf (it shows up as device `test-device`):

   ```sh
   docker compose exec traccar wget -qO- --header='Content-Type: application/json' \
     --post-data="{\"position\":{\"deviceTime\":\"$(date -u +%Y-%m-%dT%H:%M:%S.000+00:00)\",\"latitude\":-6.2,\"longitude\":106.8,\"altitude\":10,\"speed\":10,\"course\":90,\"accuracy\":0,\"valid\":true,\"attributes\":{\"ignition\":true,\"motion\":true,\"power\":12.6,\"battery\":4.1,\"sat\":9,\"rssi\":4}},\"device\":{\"name\":\"test-device\",\"uniqueId\":\"000000000000000\"}}" \
     http://telegraf:8186/traccar && echo OK
   ```

   Then choose `test-device` in Grafana. Remove it afterwards:

   ```sh
   docker compose exec influxdb influx delete --bucket traccar \
     --start 1970-01-01T00:00:00Z --stop 2100-01-01T00:00:00Z \
     --predicate '_measurement="position" AND device="test-device"'
   ```

2. Real data: when the FMB125 reports, it appears in Traccar and in Grafana within a few seconds.

Troubleshooting:

```sh
docker compose logs -f telegraf        # parse / write errors
docker compose logs -f influxdb
grep -i forward data/traccar-logs/tracker-server.log   # forwarding errors from Traccar
```

## Notes

- Only positions received **after** this setup are in InfluxDB. Older history stays in MySQL (Traccar).
- Retention: `INFLUX_RETENTION` in `.env` (default 365 days). It is applied when the bucket is created.
  To change it later: InfluxDB UI > Load Data > Buckets > `traccar` > Settings.
- If Telegraf is down, Traccar retries and keeps up to 100 pending positions (`forward.retry.*`).
- All data is stored in `data/` inside this directory (MySQL, Traccar logs, InfluxDB, Grafana). Nothing is
  mounted from outside it. To back up or move the stack, stop it (`docker compose down`) and copy the whole
  directory with `sudo cp -a`. The files in `data/` belong to the container users, and `-a` keeps those owners.
- On a shared server, keep the directory private, e.g. `chmod 700 <this directory>`: `data/` holds the databases.
- The InfluxDB port (UI/API) is published for convenience. If you don't need it from outside, set
  `INFLUX_PORT=127.0.0.1:8086` in `.env` and reach it through an SSH tunnel.
