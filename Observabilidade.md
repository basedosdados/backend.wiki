## Configurações

#### Adicionar Loki como Data Source

1. Selecione data source em configurações

![image](https://github.com/basedosdados/backend/assets/4673693/23060fd1-d472-4dc6-bec6-5f626f413db7)

2. Adicione o data source loki com a [url](http://loki-stack.observability.svc.cluster.local:3100) do service

![image](https://github.com/basedosdados/backend/assets/4673693/a8f921c7-04d2-46e6-8ad3-a4f5558cd617)

![image](https://github.com/basedosdados/backend/assets/4673693/f645e343-44b6-4164-8b6b-4df8670c6988)

<details>
<summary><b>Adicionar dashboard de backend</b></summary>
<br>

```json

```

</details>

<details>
<summary><b>Adicionar dashboard do metabase</b></summary>
<br>

```json
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": {
          "type": "grafana",
          "uid": "-- Grafana --"
        },
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "target": {
          "limit": 100,
          "matchAny": false,
          "tags": [],
          "type": "dashboard"
        },
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "fiscalYearStartMonth": 0,
  "graphTooltip": 0,
  "id": 30,
  "links": [],
  "liveNow": false,
  "panels": [
    {
      "datasource": {
        "type": "loki",
        "uid": "ZG5SePISk"
      },
      "gridPos": {
        "h": 23,
        "w": 12,
        "x": 0,
        "y": 0
      },
      "id": 4,
      "options": {
        "dedupStrategy": "none",
        "enableLogDetails": true,
        "prettifyLogMessage": false,
        "showCommonLabels": false,
        "showLabels": false,
        "showTime": false,
        "sortOrder": "Descending",
        "wrapLogMessage": false
      },
      "targets": [
        {
          "datasource": {
            "type": "loki",
            "uid": "ZG5SePISk"
          },
          "editorMode": "code",
          "expr": "{app=\"metabase\"} != `/api/health`",
          "queryType": "range",
          "refId": "A"
        }
      ],
      "title": "Logs",
      "type": "logs"
    },
    {
      "datasource": {
        "type": "loki",
        "uid": "ZG5SePISk"
      },
      "gridPos": {
        "h": 23,
        "w": 12,
        "x": 12,
        "y": 0
      },
      "id": 2,
      "options": {
        "dedupStrategy": "none",
        "enableLogDetails": true,
        "prettifyLogMessage": false,
        "showCommonLabels": false,
        "showLabels": false,
        "showTime": false,
        "sortOrder": "Descending",
        "wrapLogMessage": false
      },
      "targets": [
        {
          "datasource": {
            "type": "loki",
            "uid": "ZG5SePISk"
          },
          "editorMode": "builder",
          "expr": "{app=\"metabase\"} |= `/api/health`",
          "queryType": "range",
          "refId": "A"
        }
      ],
      "title": "Health Check",
      "type": "logs"
    }
  ],
  "schemaVersion": 37,
  "style": "dark",
  "tags": [],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-3h",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "",
  "title": "Metabase",
  "uid": "tnBIzCISz",
  "version": 4,
  "weekStart": ""
}
```
</details>