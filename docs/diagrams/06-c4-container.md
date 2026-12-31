# 06 — C4 Container

life-operating-cycles-api เป็นบริการเดี่ยวหนึ่งเรื่อง (Operating rhythm) มีฐานข้อมูลของตัวเอง โค้ดร่วมมาจาก `platform-cellkit` 2.0.2 ที่ล็อกรุ่นไว้ repo นี้ไม่มีโค้ด API กลางของตัวเอง ถือ `cell.yaml`, migrations, ไฟล์สำหรับปล่อยงาน ขั้นตอนธุรกิจอยู่ใน [01](01-business-process.md)

อ่านจาก commit `303acd24ef` เมื่อ 2026-12-31

```mermaid
flowchart TB
  CALLER["ผู้เรียก: เว็บ, MCP, งานอัตโนมัติ (ถือ token ของตัวเอง)"]
  subgraph RW["Railway project life-operating-cycles-api (Docker image เดียว)"]
    API["operating-api: FastAPI, healthcheck /health, หลับเมื่อไม่มีคนใช้"]
    PUB["operating-publisher: operating-publish, cron 5 * * * * UTC, จบแล้วปิด"]
  end
  subgraph LOCAL["เครื่องของเจ้าของ"]
    MCP["operating-mcp: stdio"]
    DBT["operating-db: migrate, provision"]
  end
  DB[("Neon Postgres: 6 ตารางข้อมูล, outbox, RLS ต่อ workspace")]
  EP["empire-platform: สิทธิ์ การบันทึกการทำงาน audit"]
  CALLER -->|HTTPS, Bearer JWT| API
  MCP -->|HTTPS, token ของผู้เรียก| API
  API -->|role operating_api| DB
  API -->|decide ก่อนอ่าน, execution รอบการเขียน| EP
  DBT -->|role operating_migrator| DB
  API -->|graph events ทันทีหลังเขียน เมื่อมี publisher token| EP
  PUB -->|role operating_publisher| DB
  PUB -->|graph events ที่ค้าง| EP
```

## ส่วนประกอบ

| ส่วน | รันที่ไหน | ทำอะไร |
|---|---|---|
| `operating-api` | Railway | API ของทุกทรัพยากรด้านล่าง ตรวจ JWT เอง แล้วถามสิทธิ์ที่ empire-platform |
| `operating-publisher` | Railway cron `5 * * * *` UTC | ส่ง event ใน outbox ที่ยังไม่ถึงปลายทาง เฉพาะ workspace ของ publisher token |
| `operating-mcp` | เครื่องที่เปิด MCP | เครื่องมือ `operating.<resource>.*` เรียก API ด้วย token ของผู้เรียก |
| `operating-db` | เครื่องของเจ้าของ | สร้างฐานข้อมูลและรัน migration ไม่ได้รันเองตอนปล่อย |

## ข้อมูล

| ทรัพยากร | เส้นทาง | ตาราง | ส่ง event |
|---|---|---|---|
| cycle | `/v1/cycles` | `cycles` | ใช่ |
| cycle-task | `/v1/cycle-tasks` | `cycle_tasks` | ไม่ |
| cycle-goal-link | `/v1/cycle-goal-links` | `cycle_goal_links` | ไม่ |
| cycle-review | `/v1/cycle-reviews` | `cycle_reviews` | ไม่ |
| kpi | `/v1/kpis` | `kpis` | ใช่ |
| kpi-measurement | `/v1/kpi-measurements` | `kpi_measurements` | ไม่ |

ความสัมพันธ์ในฐานข้อมูลเดียวกัน (foreign key):

```mermaid
erDiagram
  cycle ||--o{ cycle_task : "cycle_id"
  cycle ||--o{ cycle_goal_link : "cycle_id"
  cycle ||--o{ cycle_review : "cycle_id"
  kpi ||--o{ kpi_measurement : "kpi_id"
  cycle ||--o{ kpi_measurement : "cycle_id"
```

ช่องที่เก็บ id ไว้เฉย ๆ ไม่มีใครตรวจว่ามีจริง: `cycle-task.task_id`, `cycle-goal-link.goal_id`

## เมื่อบางส่วนล่ม

| ล่ม | ผล |
|---|---|
| empire-platform | อ่านและเขียนไม่ได้ (503) ตั้งใจให้เป็นแบบนี้ เพราะไม่รู้สิทธิ์ก็ไม่ให้ผ่าน `/health` ยังตอบปกติ |
| ฐานข้อมูล Neon | อ่านและเขียนไม่ได้ `/health` ยังตอบปกติ เพราะบอกแค่ว่าโปรแกรมเปิดอยู่ `platform-cellkit` 2.0.2 ยังไม่มี `/readyz` ที่ตรวจฐานข้อมูล |
| เฉพาะส่วนรับ event ของ empire-platform | การเขียนสำเร็จตามปกติ event ค้างใน outbox แล้วส่งใหม่ในรอบถัดไป เฉพาะ workspace ของ publisher token |

## ปล่อยและย้อนกลับ

รวมเข้า `main` แล้ว Railway ปล่อยเองหลัง CI ผ่าน ทุกบริการอยู่ Singapore ใกล้ฐานข้อมูล ย้อนกลับด้วยการ redeploy รุ่นก่อนใน Railway ส่วน migration เพิ่มไฟล์ใหม่ต่อท้ายเท่านั้น จึงไม่ย้อนตามโค้ด

Sources: `cell.yaml`, `pyproject.toml`, `.railway/railway.ts`, `Dockerfile`, `db/roles.sql`, `migrations/`; `platform-cellkit` 2.0.2: `app.py`, `platform.py`, `db.py`, `publisher.py`
