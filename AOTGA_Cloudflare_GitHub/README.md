# AOTGA Inventory Hub (Cloudflare)

ไฟล์ชุดนี้ใช้ติดตั้งผ่าน Cloudflare Workers Builds (Import a repository)

- Project name: `aotga-inventory` (ต้องตรงกับ `name` ใน wrangler.toml)
- Build command: เว้นว่าง
- Deploy command: `npx wrangler deploy`

ห้ามแก้ `name` และ `PW_ITER` ใน wrangler.toml หลังสร้าง Admin แล้ว · ห้ามลบ Worker (ข้อมูลจะหาย)
