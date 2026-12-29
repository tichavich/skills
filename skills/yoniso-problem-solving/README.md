# yoniso-problem-solving (v2.1.0)

Agent Skill สำหรับวิเคราะห์ แก้ปัญหา ออกแบบ และทบทวนซอฟต์แวร์โดยประยุกต์กรอบคิด **โยนิโสมนสิการ** ร่วมกับหลักวิศวกรรมซอฟต์แวร์ที่เน้นหลักฐาน การพิสูจน์สมมติฐาน และความปลอดภัยในการทำงานของ AI Agent

## โครงสร้างแพ็กเกจ (Progressive Disclosure)

```text
yoniso-problem-solving/
├── SKILL.md                                   # กฎแกนหลัก กระบวนการ 4 ขั้น และกติกาควบคุม Agent
├── README.md                                  # คู่มือติดตั้ง การใช้งาน และประวัติการปรับปรุง
├── references/                                # เอกสารอ้างอิงเฉพาะทาง (Agent โหลดเฉพาะที่จำเป็น)
│   ├── modes-debug-performance.md             # แนวทางโหมด DEBUG, PERFORMANCE และ INCIDENT
│   ├── modes-design-decision-review.md        # แนวทางโหมด DESIGN (Data Rules), DECISION และ REVIEW
│   ├── yoniso-10-methods.md                   # ตารางวิธีคิดโยนิโสมนสิการ 10 แบบและข้อควรระวัง
│   └── output-templates.md                    # แบบฟอร์มตาราง โครงสร้างคำตอบ และตัวอย่างเต็ม
└── examples/                                  # Prompt Templates + เกณฑ์ตรวจพฤติกรรม (Eval Checklist)
    ├── example_analyze_bug_before_fixing_code.md
    ├── example_decide_redis.md
    ├── example_design_web_application.md
    ├── example_performance_bottleneck.md
    ├── example_review_and_postmortem.md
    ├── example_quick_fix.md
    └── example_incident_mitigation.md
```

## การติดตั้งและใช้งาน

1. เปิด Terminal ในโปรเจกต์ที่จะใช้ แล้วติดตั้งด้วย Skills CLI (ต้องมี Node.js) เลือกเฉพาะเครื่องมือที่ใช้หลัง `--agent`

   ```sh
   npx skills add tichavich/skills --skill yoniso-problem-solving --agent codex gemini-cli claude-code
   ```

2. เรียกใช้โดยระบุชื่อ Skill หรือให้ Agent ตรวจจับจาก `description` โดยอัตโนมัติ
3. สามารถคัดลอก Prompt ในโฟลเดอร์ `examples/` ไปปรับใช้งานจริง และใช้ส่วน `Eval Checklist` ท้ายแต่ละไฟล์เพื่อทดสอบว่า Agent ทำตามกฎของ Skill ครบถ้วนหรือไม่

## สิ่งที่ปรับปรุงในเวอร์ชัน 2.1.0

- **ปรับชื่อให้เป็นมาตรฐานเดียว:** เปลี่ยน `name` เป็น `yoniso-problem-solving` ให้ตรงกันทุกไฟล์ และคุมเวอร์ชันผ่าน `metadata.version: "2.1.0"`
- **เพิ่ม Negative Triggers:** ระบุเงื่อนไขที่ไม่ควรเรียกใช้ Skill ใน `description` เพื่อลดการโหลดเกินจำเป็นในงานง่าย ๆ
- **จัดโครงสร้างแบบ Progressive Disclosure:** แยกแนวทางเฉพาะโหมด วิธีคิด 10 แบบ และแบบฟอร์ม/ตัวอย่างไปยังโฟลเดอร์ `references/` เพื่อลดการใช้ Context Window และลดปัญหาโมเดลลืมกฎกลางไฟล์
- **เพิ่ม Circuit Breaker:** กำหนดเงื่อนไขหยุดวนแก้เมื่อทดสอบไม่ผ่านครบ 2–3 รอบหรือพบผลกระทบเกินขอบเขต
- **เพิ่มกติกา Multi-turn และโหมด `INCIDENT`:** ป้องกันการพิมพ์โครงสร้าง 11 หัวข้อซ้ำทุกรอบ และเพิ่มโครงสร้างคำตอบสำหรับเหตุขัดข้องเร่งด่วนโดยเฉพาะ
- **กำกับ Internal Pre-flight Check:** ระบุชัดเจนว่า Checklist ตรวจคุณภาพก่อนส่งเป็น Internal Check ไม่ต้องพิมพ์ต่อท้ายคำตอบ
- **ขยายชุดตัวอย่างให้ครบทุกโหมดและระดับ:** เพิ่มตัวอย่างโหมด `PERFORMANCE`, `REVIEW` (Postmortem), ระดับ `QUICK`, และเหตุขัดข้อง `INCIDENT` พร้อม `Eval Checklist` ในทุกไฟล์
