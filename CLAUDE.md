# Project Overview: SME Omnichannel CRM AI Agent
ระบบบริหารจัดการความสัมพันธ์ลูกค้าและปิดการขายอัตโนมัติ (Omnichannel CRM) สำหรับธุรกิจ SME 
ขับเคลื่อนด้วย n8n เป็น Workflow Engine, NocoDB เป็นคลังข้อมูลลูกค้า และ Claude เป็นสมองในการคิดวิเคราะห์

## Tech Stack
- Backend Automation: n8n (Self-hosted)
- Database & State Management: NocoDB / PostgreSQL
- AI Reasoning: Claude 3.5 Sonnet / Claude 3 Opus (ผ่าน API)
- Channels: TikTok Webhook, Facebook Graph API, Instagram Graph API, LINE Messaging API

## Coding & Architectural Conventions
- การเชื่อมต่อทั้งหมดจะทำผ่าน REST API ของ n8n และ NocoDB เป็นหลัก
- ห้ามเขียนโค้ดต่อตรงเข้าฐานข้อมูลหลักแบบ Hard-coded ให้ผ่าน API Layer เท่านั้น
- ยึดหลัก Modular Structure: แยกกฎธุรกิจ อารมณ์แบรนด์ และตัวควบคุมความปลอดภัยออกจากกัน

## Hard Safety Rules (Stop Gates - Automation Level 5)
1. **Data Leakage Boundary:** ห้ามแชร์ข้อมูลเบอร์โทรศัพท์และที่อยู่ของลูกค้ารายหนึ่งให้ลูกค้าอีกรายทราบเด็ดขาด
2. **Context Validation Gate:** ก่อนที่ AI จะสร้างลิงก์หรืออนุมัติส่งราคา/ลิงก์ชำระเงิน จะต้องมีการตรวจสอบสถานะใน NocoDB ก่อนว่าลูกค้าให้ข้อมูล (ชื่อ, เบอร์โทร, ความต้องการสินค้า) ครบถ้วนแล้วเท่านั้น หากข้อมูลไม่ครบ ให้ระบบสั่ง "หยุด (Exit 2)" และดึงมนุษย์เข้ามาแทรกแซงทันที
3. **Brand Voice Standard:** การตอบกลับลูกค้าต้องอ้างอิงจากกฎใน `rules/brand-voice.md` เสมอ ห้ามแสดงความเห็นส่วนตัวหรือหลุดคำพูดที่ไม่เป็นมืออาชีพ

## Useful Slash Commands
- `/scaffold` : สร้างโครงสร้างโฟลเดอร์สำหรับกฎ (rules/) หรือทักษะใหม่ (skills/)
- `/review-flow` : ตรวจสอบ Logic ของ n8n Workflow JSON ว่ามีช่องโหว่ความปลอดภัยหรือไม่
- `/update-memory` : บันทึกบทเรียนหรือ Decision สำคัญลงในโฟลเดอร์ memory/
