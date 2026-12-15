# Grafana configuration

Grafana used to have its datasources, alerting, and dashboards provisioned from files under `src/development/grafana/configurations/`.
That configuration is now stored the same way as anything else configured by hand in the UI: in Grafana's own Postgres-backed database (`GF_DATABASE_*` in `src/development/grafana/compose.yaml`), which already persists across restarts.
Hardcoding it as files added no reliability and made it harder to change on a live instance, so it has been removed in favor of the steps below.

Apply these once per environment, after Grafana's first login (`src/development/grafana/compose.yaml` provisions the admin credentials).

## Datasources

Add both under **Connections → Data sources → Add new data source**.

### PostgreSQL

| Setting | Value |
| --- | --- |
| Type | `PostgreSQL` |
| Host URL | `postgres:5432` |
| Database name | the value of the `postgres-db` secret |
| Username | the value of the `postgres-role-service-grafana-username` secret |
| Password | the value of the `postgres-role-service-grafana-password` secret |
| TLS/SSL mode | `disable` |
| Version | `15.0` |

### Prometheus

| Setting | Value |
| --- | --- |
| Type | `Prometheus` |
| Prometheus server URL | `http://prometheus:9090` |
| HTTP Method | `POST` |
| Manage alerts via Alerting UI | on |
| Cache level | `High` |
| Incremental querying, overlap window | `10m` |

## Alerting

### Discord contact point

Add under **Alerting → Contact points → Add contact point**.

| Setting | Value |
| --- | --- |
| Name | `Discord` |
| Integration | `Discord` |
| Webhook URL | the value of the `grafana-discord-webhook` secret |
| Use Discord's username | off |

Optionally customize the message template so alerts render with the annotations, labels, and links formatted for Discord:

````
{{ define "__alert_details" }}
{{ range . }}
⏰ **Started At:** {{ .StartsAt }}{{ if ne .EndsAt.String "0001-01-01 00:00:00 +0000 UTC" }}
🛑 **Ended At:** {{ .EndsAt }}{{ end }}

📝 **Annotations**
{{ range .Annotations.SortedPairs }}- `{{ .Name }}` = {{ .Value }}
{{ end }}🏷️ **Labels**
{{ range .Labels.SortedPairs }}- `{{ .Name }}` = {{ .Value }}
{{ end }}{{ if .GeneratorURL }}
🔗 [Alert rule]({{ .GeneratorURL }}){{ end }}{{ if .DashboardURL }}
📊 [Dashboard]({{ .DashboardURL }}){{ end }}{{ if .PanelURL }}
📈 [Panel]({{ .PanelURL }}){{ end }}{{ if .SilenceURL }}
🔕 [Silence this alert]({{ .SilenceURL }}){{ end }}{{ end }}{{ end }}{{ define "default.message_custom" }}{{ if .Alerts.Firing }}## 🚨 **Firing Alerts**
{{ template "__alert_details" .Alerts.Firing }}{{ end }}{{ if .Alerts.Resolved }}## ✅ **Resolved Alerts**
{{ template "__alert_details" .Alerts.Resolved }}{{ end }}{{ end }}{{ template "default.message_custom" . }}
````

### Alert rule: notifications pending

Add under **Alerting → Alert rules → New alert rule**, in the `Infrastructure` folder.

- **Query (A)**, on the PostgreSQL datasource, code mode: `SELECT COUNT(1) FROM vibetype_private.notification WHERE is_acknowledged IS NULL OR is_acknowledged IS FALSE`
- **Reduce (B)**: last of A
- **Threshold (C)**: B is above 0, this is the alert condition
- **Evaluation**: every `10s`, for `1m`, group `Critical`, repeat every 7 days
- **No data / error state**: `NoData` / `Error`
- **Summary annotation**: "There are notifications which are not sent out, or at least not marked as acknowledged."
- **Contact point**: `Discord`

### Alert rule: change data capture stalled

Add under **Alerting → Alert rules → New alert rule**, in the `Infrastructure` folder.

This catches a missing, disconnected, or lagging Debezium replication slot well before Postgres invalidates it at `max_slot_wal_keep_size`.
The notifications pending rule only fires once a notification is created, so it misses a stalled pipeline during quiet periods.

- **Query (A)**, on the PostgreSQL datasource, code mode: `SELECT COUNT(*) FILTER (WHERE s.active AND s.wal_status IN ('reserved', 'extended') AND pg_wal_lsn_diff(pg_current_wal_lsn(), s.confirmed_flush_lsn) < 268435456) FROM (SELECT 1) AS x LEFT JOIN pg_replication_slots AS s ON s.slot_name = 'debezium'`
- **Reduce (B)**: last of A
- **Threshold (C)**: B is below 1, this is the alert condition
- **Evaluation**: every `30s`, for `5m`, group `Critical`, repeat every 7 days
- **No data / error state**: `Alerting` / `Error`
- **Summary annotation**: "The change data capture's replication slot is missing, inactive, or more than 256 MB behind, so database changes are not streamed."
- **Contact point**: `Discord`

### Alert rule: metrics compaction failing

Add under **Alerting → Alert rules → New alert rule**, in the `Infrastructure` folder.

This catches Prometheus failing to compact its time series database, for example when a write was cut short by a full disk and left a corrupt write-ahead log segment behind.
The write-ahead log is then never truncated and keeps growing until the disk is full, without anything else looking wrong.

- **Query (A)**, on the Prometheus datasource: `increase(prometheus_tsdb_compactions_failed_total[3h])`
- **Reduce (B)**: last of A
- **Threshold (C)**: B is above 0, this is the alert condition
- **Evaluation**: every `1m`, for `0s`, group `Critical`, repeat every 1 day
- **No data / error state**: `Alerting` / `Error`
- **Summary annotation**: "Prometheus failed to compact its time series database, so its write-ahead log is no longer truncated and grows until the disk is full."
- **Contact point**: `Discord`

### Alert rule: sign-in failure burst

Add under **Alerting → Alert rules → New alert rule**, in the `Security` folder.

This catches credential stuffing, where many accounts are tried from many addresses so that neither the reverse proxy's limit per address nor the throttle per account stops it.
It needs the `vibetype_private.rate_limit` table from sqitch's `rate_limit` migration.

- **Query (A)**, on the PostgreSQL datasource, code mode: `SELECT COUNT(*) FROM vibetype_private.rate_limit WHERE action = 'jwt_create' AND last_at > CURRENT_TIMESTAMP - INTERVAL '5 minutes'`
- **Reduce (B)**: last of A
- **Threshold (C)**: B is above 50, this is the alert condition
- **Evaluation**: every `1m`, for `0s`, group `Security`, repeat every 1 day
- **No data / error state**: `OK` / `Error`
- **Summary annotation**: "More than 50 accounts or unknown identifiers failed to sign in within 5 minutes, which suggests an automated attack."
- **Contact point**: `Discord`

### Alert rule: sign-in throttled persistently

Add under **Alerting → Alert rules → New alert rule**, in the `Security` folder.

This catches someone guessing the password of one account over a long time.
Ten failures in a row are only reached after waiting through the throttle's growing delays, so a user who forgot their password rarely gets there.

- **Query (A)**, on the PostgreSQL datasource, code mode: `SELECT COUNT(*) FROM vibetype_private.rate_limit WHERE action = 'jwt_create' AND count >= 10`
- **Reduce (B)**: last of A
- **Threshold (C)**: B is above 0, this is the alert condition
- **Evaluation**: every `1m`, for `0s`, group `Security`, repeat every 1 day
- **No data / error state**: `OK` / `Error`
- **Summary annotation**: "An account or unknown identifier failed to sign in at least 10 times in a row, which suggests its password is being guessed."
- **Contact point**: `Discord`

### Alert rule: updates pending

Add under **Alerting → Alert rules → New alert rule**, in the `Infrastructure` folder.

This catches a node whose automatic updates stopped installing, or whose packages come from a source that they do not cover.
It needs the update metrics from [`multi-node.md`](multi-node.md#update-metrics).

- **Query (A)**, on the Prometheus datasource: `sum by (instance) (apt_upgrades_pending) or 0 * max by (instance) (node_reboot_required)`
  The collector writes no pending upgrade line while nothing is pending, so the second half reports 0 for every node it ran on, and no data then only means that the collector is missing, which the stale package lists rule catches.
- **Reduce (B)**: last of A
- **Threshold (C)**: B is above 0, this is the alert condition
- **Evaluation**: every `5m`, for `2d`, group `Maintenance`, repeat every 1 day
- **No data / error state**: `OK` / `Error`
- **Summary annotation**: "A node has had package upgrades pending for two days, so its automatic updates are not installing them."
- **Contact point**: `Discord`

### Alert rule: reboot pending

Add under **Alerting → Alert rules → New alert rule**, in the `Infrastructure` folder.

This catches a node that installed an update needing a reboot, such as a new kernel, but did not reboot into it.
It needs the update metrics from [`multi-node.md`](multi-node.md#update-metrics).

- **Query (A)**, on the Prometheus datasource: `max by (instance) (node_reboot_required)`
- **Reduce (B)**: last of A
- **Threshold (C)**: B is above 0, this is the alert condition
- **Evaluation**: every `5m`, for `2d`, group `Maintenance`, repeat every 1 day
- **No data / error state**: `OK` / `Error`
- **Summary annotation**: "A node has needed a reboot for two days, so it still runs code that an update replaced."
- **Contact point**: `Discord`

### Alert rule: package lists stale

Add under **Alerting → Alert rules → New alert rule**, in the `Infrastructure` folder.

This catches a node that stopped refreshing its package lists, which hides pending upgrades from the rule above.
Without any update metrics at all, it fires as well.

- **Query (A)**, on the Prometheus datasource: `time() - max by (instance) (apt_package_cache_timestamp_seconds)`
- **Reduce (B)**: last of A
- **Threshold (C)**: B is above 172800, this is the alert condition
- **Evaluation**: every `5m`, for `1h`, group `Maintenance`, repeat every 1 day
- **No data / error state**: `Alerting` / `Error`
- **Summary annotation**: "A node has not refreshed its package lists for two days, so new updates are neither installed nor reported."
- **Contact point**: `Discord`

## Dashboards

Add under **Dashboards → New → Import**.

The following were provisioned from public community dashboards and can be reimported straight from grafana.com, entering the dashboard ID directly in the import screen:

| Dashboard | grafana.com ID |
| --- | --- |
| cAdvisor | `19792` |
| Node Exporter Full | `1860` |

The `Redpanda Ops Dashboard`, `Grafana metrics`, and `Prometheus 2.0 Stats` dashboards were also provisioned from community sources, but without a recorded grafana.com ID.
Search grafana.com's dashboard library by name, or recover the exact JSON that was previously provisioned from this repository's git history (`git log --diff-filter=D -- 'src/development/grafana/configurations/dashboards/**'`) and import it via **Upload dashboard JSON file**.

Two dashboards were specific to this project rather than imported from the community, both querying the PostgreSQL datasource. Recreate their panels as needed:

**KPIs** (folder `Management`):

| Panel | Type | Query |
| --- | --- | --- |
| Monthly active users | Stat | `SELECT COUNT(DISTINCT id) FROM vibetype_private.account WHERE last_activity >= NOW() - INTERVAL '30 days'` |
| Last user activity | Bar chart | `SELECT DATE_TRUNC('month', last_activity) AS month, COUNT(*) AS "Active user count" FROM vibetype_private.account GROUP BY DATE_TRUNC('month', last_activity) ORDER BY month` |
| User count | Time series | `SELECT created_at as time, row_number() OVER (ORDER BY created_at) FROM vibetype_private.account` |
| Accounts | Stat | `SELECT COUNT(*) FROM vibetype_private.account` |

**Operations** (folder `Infrastructure`):

| Panel | Type | Query |
| --- | --- | --- |
| Notifications pending | Stat | `SELECT COUNT(1) FROM vibetype_private.notification WHERE is_acknowledged IS FALSE` |

The full JSON for both, including panel layout and styling, is likewise recoverable from git history at the same path as above.
