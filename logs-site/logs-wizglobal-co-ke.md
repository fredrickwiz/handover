## Stream Logs (UM, NGINX etc) to logs.wizglobal.co.ke (Grafana)

### 1. Create credentials for push endpoint
Your push location requires both a client certificate signed by `loki_ca.crt` and a basic-auth user.

On the log server (Infra Test Server):
```bash
# basic auth user
sudo htpasswd /etc/nginx/.htpasswd laravel-kura-test

# client cert (needs the CA key that matches loki_ca.crt)
openssl genrsa -out client.key 4096
openssl req -new -key client.key -subj "/CN=kura-test" -out client.csr
openssl x509 -req -in client.csr -CA loki_ca.crt -CAkey loki_ca.key \
  -CAcreateserial -out client.crt -days 365

```

**NOTE**: The users already created and found in /etc/nginx/.htpasswd use the same password. Refer to Hand over Word Document for password

Copy `client.crt` and `client.key` to the target server at `/etc/alloy/certs/`

Test before going further. A `204` means the nginx and Loki side works:
```bash
curl -i --cert client.crt --key client.key -u laravel-kura-test:PASSWORD \
  -H "Content-Type: application/json" -X POST \
  https://loki-logs.wizglobal.co.ke/loki/api/v1/push \
  --data '{"streams":[{"stream":{"job":"curltest"},"values":[["'$(date +%s%N)'","hello"]]}]}'
```

### 2. Install Alloy on the target server
```bash
sudo mkdir -p /etc/apt/keyrings
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update && sudo apt-get install -y alloy

# let alloy read the Laravel logs and certs
sudo usermod -aG www-data alloy
sudo chown -R alloy:alloy /etc/alloy/certs && sudo chmod 600 /etc/alloy/certs/client.key
```

### 3. Configure Alloy on the target server
`/etc/alloy/config.alloy`:
```conf
local.file_match "laravel" {
  path_targets = [{
    __path__ = "/var/www/unitmasterv2/storage/logs/*.log", // CHANGE THIS IF NEEDED
    job      = "laravel",
    app      = "unitmasterv2", // CHANGE THIS IF NEEDED
    host     = "kura-test", // CHANGE THIS IF NEEDED
  }]
  sync_period = "10s"
}

loki.source.file "laravel" {
  targets       = local.file_match.laravel.targets
  forward_to    = [loki.process.laravel.receiver]
  tail_from_end = true   // avoids Loki rejecting old entries (default max age is 7 days)
}

loki.process "laravel" {
  // Join multi-line entries (the array ( ... ) dumps and stack traces)
  stage.multiline {
    firstline     = `^\[\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\]`
    max_wait_time = "3s"
  }

  // Parse "[2026-09-29 09:17:57] local.INFO: message"
  stage.regex {
    expression = `^\[(?P<ts>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2})\] (?P<channel>\w+)\.(?P<level>[A-Z]+):`
  }

  stage.timestamp {
    source   = "ts"
    format   = "2006-01-02 15:04:05"
    location = "Africa/Nairobi"   // Must match 'timezone' in config/app.php (Unitmaster)
  }

  stage.labels {
    values = { level = "", channel = "" }
  }

  // Redact CSRF tokens (your screenshot shows them in the logs)
  stage.replace {
    expression = `'_token' => '([^']+)'`
    replace    = "[REDACTED]"
  }

  // The filename changes daily; keep it out of the stream labels
  stage.label_drop {
    values = ["filename"]
  }

  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "https://loki-logs.wizglobal.co.ke/loki/api/v1/push"

    basic_auth {
      username = "laravel-kura-test"
      password = sys.env("LOKI_PASSWORD")
    }

    tls_config {
      cert_file = "/etc/alloy/certs/client.crt" // Certificate
      key_file  = "/etc/alloy/certs/client.key" // Key
    }
  }
}
```

Put the password in `/etc/default/alloy`:
> LOKI_PASSWORD=your-password

Then start it:

```bash
sudo systemctl enable --now alloy
sudo systemctl restart alloy
journalctl -u alloy -f      # watch for 403 (cert), 401 (basic auth) or permission errors
```

### 4. Add Loki as a datasource in Grafana
If Loki and Grafana are on the same server, set the datasource URL to http://127.0.0.1:3100 and skip the proxy. Choose 'No Authentication'

### 5. Query in Grafana
```conf
{job="laravel"}
{job="laravel", level="ERROR"}
{job="laravel"} |= "login"
```

### 6. Write a fresh log line to verify it lands in the log file
```bash
cd /var/www/unitmasterv2
php artisan tinker --execute="Log::info('alloy test');"
ls -t storage/logs/ | head -3
tail -n 3 storage/logs/$(ls -t storage/logs/laravel-*.log | head -1 | xargs basename)
```

You should see alloy test at the end of the newest laravel-*.log. If you don't, the app isn't writing there. Check LOG_CHANNEL in .env, and that you're running the same app copy that Alloy is watching.

### 7. Ask Alloy what it did with it
```bash
curl -s localhost:12345/metrics | grep -E \
'loki_source_file_read_lines_total|loki_write_sent_entries_total|loki_write_dropped_entries_total|loki_write_request_duration_seconds_count'
```

### 8. Create a dashboard for the logs
In Grafana, go to Dashboards -> New -> Import

You can paste the following contents. Use this below as a sample:
```conf
{
  "title": "Laravel Logs",
  "uid": "laravel-logs-unitmaster",
  "tags": ["laravel", "loki"],
  "timezone": "browser",
  "schemaVersion": 39,
  "version": 1,
  "refresh": "30s",
  "time": { "from": "now-6h", "to": "now" },
  "templating": {
    "list": [
      {
        "name": "ds",
        "label": "Datasource",
        "type": "datasource",
        "query": "loki",
        "current": {},
        "hide": 0
      },
      {
        "name": "app",
        "label": "App",
        "type": "query",
        "datasource": { "type": "loki", "uid": "${ds}" },
        "query": "label_values({job=\"laravel\"}, app)",
        "refresh": 2,
        "includeAll": true,
        "allValue": ".*",
        "multi": true,
        "current": { "text": "All", "value": "$__all" }
      },
      {
        "name": "level",
        "label": "Level",
        "type": "query",
        "datasource": { "type": "loki", "uid": "${ds}" },
        "query": "label_values({job=\"laravel\"}, level)",
        "refresh": 2,
        "includeAll": true,
        "allValue": ".*",
        "multi": true,
        "current": { "text": "All", "value": "$__all" }
      },
      {
        "name": "search",
        "label": "Search text",
        "type": "textbox",
        "query": "",
        "current": { "text": "", "value": "" }
      }
    ]
  },
  "panels": [
    {
      "id": 1,
      "type": "stat",
      "title": "Total log entries",
      "gridPos": { "x": 0, "y": 0, "w": 8, "h": 4 },
      "datasource": { "type": "loki", "uid": "${ds}" },
      "targets": [
        {
          "refId": "A",
          "queryType": "instant",
          "expr": "sum(count_over_time({job=\"laravel\", app=~\"$app\"}[$__range])) or vector(0)"
        }
      ],
      "options": { "reduceOptions": { "calcs": ["lastNotNull"] }, "colorMode": "value", "graphMode": "none" },
      "fieldConfig": { "defaults": { "noValue": "0", "color": { "mode": "fixed", "fixedColor": "blue" } }, "overrides": [] }
    },
    {
      "id": 2,
      "type": "stat",
      "title": "Errors (ERROR and above)",
      "gridPos": { "x": 8, "y": 0, "w": 8, "h": 4 },
      "datasource": { "type": "loki", "uid": "${ds}" },
      "targets": [
        {
          "refId": "A",
          "queryType": "instant",
          "expr": "sum(count_over_time({job=\"laravel\", app=~\"$app\", level=~\"ERROR|CRITICAL|ALERT|EMERGENCY\"}[$__range])) or vector(0)"
        }
      ],
      "options": { "reduceOptions": { "calcs": ["lastNotNull"] }, "colorMode": "background", "graphMode": "none" },
      "fieldConfig": {
        "defaults": {
          "noValue": "0",
          "color": { "mode": "thresholds" },
          "thresholds": { "mode": "absolute", "steps": [ { "color": "green", "value": null }, { "color": "red", "value": 1 } ] }
        },
        "overrides": []
      }
    },
    {
      "id": 3,
      "type": "stat",
      "title": "Warnings",
      "gridPos": { "x": 16, "y": 0, "w": 8, "h": 4 },
      "datasource": { "type": "loki", "uid": "${ds}" },
      "targets": [
        {
          "refId": "A",
          "queryType": "instant",
          "expr": "sum(count_over_time({job=\"laravel\", app=~\"$app\", level=\"WARNING\"}[$__range])) or vector(0)"
        }
      ],
      "options": { "reduceOptions": { "calcs": ["lastNotNull"] }, "colorMode": "background", "graphMode": "none" },
      "fieldConfig": {
        "defaults": {
          "noValue": "0",
          "color": { "mode": "thresholds" },
          "thresholds": { "mode": "absolute", "steps": [ { "color": "green", "value": null }, { "color": "orange", "value": 1 } ] }
        },
        "overrides": []
      }
    },
    {
      "id": 4,
      "type": "timeseries",
      "title": "Log volume by level",
      "gridPos": { "x": 0, "y": 4, "w": 16, "h": 8 },
      "datasource": { "type": "loki", "uid": "${ds}" },
      "targets": [
        {
          "refId": "A",
          "legendFormat": "{{level}}",
          "expr": "sum by (level) (count_over_time({job=\"laravel\", app=~\"$app\", level=~\"$level\"} |~ \"(?i)$search\" [$__auto]))"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "custom": { "drawStyle": "bars", "fillOpacity": 80, "stacking": { "mode": "normal", "group": "A" }, "lineWidth": 1 },
          "unit": "short",
          "noValue": "0"
        },
        "overrides": [
          { "matcher": { "id": "byName", "options": "ERROR" },     "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "red" } } ] },
          { "matcher": { "id": "byName", "options": "CRITICAL" },  "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "dark-red" } } ] },
          { "matcher": { "id": "byName", "options": "WARNING" },   "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "orange" } } ] },
          { "matcher": { "id": "byName", "options": "INFO" },      "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "green" } } ] },
          { "matcher": { "id": "byName", "options": "DEBUG" },     "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "blue" } } ] }
        ]
      },
      "options": { "legend": { "displayMode": "list", "placement": "bottom" }, "tooltip": { "mode": "multi" } }
    },
    {
      "id": 5,
      "type": "piechart",
      "title": "Share by level",
      "gridPos": { "x": 16, "y": 4, "w": 8, "h": 8 },
      "datasource": { "type": "loki", "uid": "${ds}" },
      "targets": [
        {
          "refId": "A",
          "queryType": "instant",
          "legendFormat": "{{level}}",
          "expr": "sum by (level) (count_over_time({job=\"laravel\", app=~\"$app\"}[$__range]))"
        }
      ],
      "options": {
        "pieType": "donut",
        "reduceOptions": { "calcs": ["lastNotNull"] },
        "legend": { "displayMode": "table", "placement": "right", "values": ["value"] }
      },
      "fieldConfig": {
        "defaults": {},
        "overrides": [
          { "matcher": { "id": "byName", "options": "ERROR" },     "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "red" } } ] },
          { "matcher": { "id": "byName", "options": "CRITICAL" },  "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "dark-red" } } ] },
          { "matcher": { "id": "byName", "options": "WARNING" },   "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "orange" } } ] },
          { "matcher": { "id": "byName", "options": "INFO" },      "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "green" } } ] },
          { "matcher": { "id": "byName", "options": "DEBUG" },     "properties": [ { "id": "color", "value": { "mode": "fixed", "fixedColor": "blue" } } ] }
        ]
      }
    },
    {
      "id": 6,
      "type": "logs",
      "title": "Errors and above",
      "gridPos": { "x": 0, "y": 12, "w": 24, "h": 9 },
      "datasource": { "type": "loki", "uid": "${ds}" },
      "targets": [
        {
          "refId": "A",
          "expr": "{job=\"laravel\", app=~\"$app\", level=~\"ERROR|CRITICAL|ALERT|EMERGENCY\"} |~ \"(?i)$search\""
        }
      ],
      "options": {
        "showTime": true,
        "wrapLogMessage": true,
        "prettifyLogMessage": false,
        "enableLogDetails": true,
        "sortOrder": "Descending",
        "dedupStrategy": "none"
      }
    },
    {
      "id": 7,
      "type": "logs",
      "title": "All logs (filtered by Level and Search)",
      "gridPos": { "x": 0, "y": 21, "w": 24, "h": 13 },
      "datasource": { "type": "loki", "uid": "${ds}" },
      "targets": [
        {
          "refId": "A",
          "expr": "{job=\"laravel\", app=~\"$app\", level=~\"$level\"} |~ \"(?i)$search\""
        }
      ],
      "options": {
        "showTime": true,
        "wrapLogMessage": true,
        "prettifyLogMessage": false,
        "enableLogDetails": true,
        "sortOrder": "Descending",
        "dedupStrategy": "none"
      }
    }
  ]
}
```

Once you have finished editing the configuration you have pasted, proceed to click on Import. The dashboard will now be visible

![logs dashboard](./logs-site.png)

