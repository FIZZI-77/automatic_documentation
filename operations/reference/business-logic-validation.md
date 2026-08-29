# Проверка покрытия бизнес-логики

Автоматическая проверка итогового пакета документации.

- Сервисов с разделом полной бизнес-логики: **15/15**
- Сервисов с отдельной Eraser-схемой бизнес-процесса: **15/15**
- Проверено локальных ссылок: **365**
- Битых локальных ссылок: **0**
- Некорректных `.eraserdiagram`: **0**

```json
{
  "total_files": 111,
  "markdown_files": 52,
  "eraserdiagram_files": 59,
  "services_documented": 15,
  "services_with_business_diagram": 15,
  "checked_relative_links": 365,
  "broken_links": [],
  "invalid_eraserdiagram_headers": [],
  "eraserdiagram_types": {
    "sequence-diagram": 41,
    "entity-relationship-diagram": 15,
    "cloud-architecture-diagram": 1,
    "flow-chart": 2
  },
  "embedded_diagram_types": {
    "entity-relationship-diagram": 15,
    "sequence-diagram": 38,
    "flow-chart": 6,
    "cloud-architecture-diagram": 1
  },
  "missing_required_directories": [],
  "service_pages": {
    "auth": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 568,
      "bytes": 36733
    },
    "profile": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 597,
      "bytes": 36415
    },
    "department": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 292,
      "bytes": 15634
    },
    "brigade": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 689,
      "bytes": 38035
    },
    "ticket": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 568,
      "bytes": 30531
    },
    "dispatch": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 399,
      "bytes": 18722
    },
    "location": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 443,
      "bytes": 20565
    },
    "routing": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 398,
      "bytes": 18404
    },
    "file": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 357,
      "bytes": 15706
    },
    "sla": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 455,
      "bytes": 21771
    },
    "notification": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 529,
      "bytes": 24444
    },
    "audit": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 261,
      "bytes": 11239
    },
    "analytics": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 301,
      "bytes": 13310
    },
    "report": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 388,
      "bytes": 17539
    },
    "asset": {
      "business_logic_section": true,
      "business_diagram_link": true,
      "lines": 606,
      "bytes": 30264
    }
  }
}
```
