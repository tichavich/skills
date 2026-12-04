# Agent Skills

คลัง skill สำหรับ Codex CLI, Gemini CLI และ Claude Code แต่ละ skill มีต้นฉบับอยู่ใน `skills/<ชื่อ>/SKILL.md` เมื่อแก้ขั้นตอนการทำงาน จึงแก้ที่ไฟล์เดียวสำหรับทั้งสามเครื่องมือ

| Skill | ใช้เมื่อ |
| --- | --- |
| [causal-bug-analysis](skills/causal-bug-analysis/SKILL.md) | มีบั๊กหรือสงสัย regression และต้องการพิสูจน์เงื่อนไขที่ทำให้เกิดจากเส้นทางโค้ด |
| [four-noble-truths](skills/four-noble-truths/SKILL.md) | วิเคราะห์ incident หรือเขียน postmortem ตั้งแต่อาการและเหตุไปจนถึงวิธีป้องกันการเกิดซ้ำ |
| [iddhipada-development](skills/iddhipada-development/SKILL.md) | วางเป้าหมาย ลงมือพัฒนา และตรวจผลทีละขั้นตามแนวอิทธิบาท 4 |
| [web-ui-design-foundation](skills/web-ui-design-foundation/SKILL.md) | ออกแบบหรือรีวิวหน้าจอ ฟอร์ม และการเข้าถึงตามเส้นทางที่ผู้ใช้ทำงานจริง |
| [yoniso-problem-solving](skills/yoniso-problem-solving/SKILL.md) | วิเคราะห์ปัญหาซอฟต์แวร์และเปรียบเทียบทางเลือกจากหลักฐานและข้อจำกัด |
| [yoniso-webapp-design](skills/yoniso-webapp-design/SKILL.md) | แปลงความต้องการและโมเดลธุรกิจเป็นขอบเขต ระบบข้อมูล และ blueprint ของเว็บแอป |

## ติดตั้งในโปรเจกต์

เปิด Terminal ใน **โปรเจกต์ที่จะใช้ skill** แล้วเลือกคำสั่งตามแหล่งต้นฉบับ ต้องมี Node.js และ `npx` เพื่อเรียก [Skills CLI](https://github.com/vercel-labs/skills)

**จากสำเนาในเครื่อง** เปลี่ยนพาธให้ตรงกับตำแหน่งที่ clone คลังนี้ไว้

```powershell
npx skills add "D:/developer/skills" --list
npx skills add "D:/developer/skills" --skill web-ui-design-foundation --agent codex gemini-cli claude-code
```

**จาก GitHub** เมื่อเผยแพร่ skill ขึ้น `tichavich/skills` แล้ว

```sh
npx skills add tichavich/skills --list
npx skills add tichavich/skills --skill web-ui-design-foundation --agent codex gemini-cli claude-code
```

แทน `web-ui-design-foundation` ด้วยชื่อจากตาราง หรือใช้ `--skill "*"` เพื่อติดตั้งทั้งชุด เลือกการติดตั้งระดับโปรเจกต์หากตัวติดตั้งถามขอบเขต หากต้องการใช้ข้ามโปรเจกต์สำหรับผู้ใช้ปัจจุบัน ให้เติม `--global` ท้ายคำสั่งติดตั้ง

## เรียกใช้

เปิดเครื่องมือในโปรเจกต์ปลายทาง ตัวอย่างต่อไปนี้ใช้ skill สำหรับรีวิว UI

| เครื่องมือ | ตรวจว่าเห็น skill | ตัวอย่างข้อความในเครื่องมือ |
| --- | --- | --- |
| [Codex CLI](https://learn.chatgpt.com/docs/build-skills) | พิมพ์ `$` แล้วค้นหาชื่อ skill | `$web-ui-design-foundation ช่วยรีวิวฟอร์มสมัครสมาชิก` |
| [Gemini CLI](https://geminicli.com/docs/cli/tutorials/skills-getting-started/) | พิมพ์ `/skills list` ใน workspace ที่เชื่อถือแล้ว | `ใช้ skill web-ui-design-foundation ช่วยรีวิวฟอร์มสมัครสมาชิก` |
| [Claude Code](https://code.claude.com/docs/en/skills) | พิมพ์ `/web-ui` แล้วดูรายการคำสั่งที่ตรงกัน | `/web-ui-design-foundation ช่วยรีวิวฟอร์มสมัครสมาชิก` |

ถ้าเปิด Gemini CLI ค้างไว้ตอนติดตั้ง ให้ใช้ `/skills reload` แล้วตรวจรายการอีกครั้ง

## เพิ่ม skill ในคลัง

สร้างหรือแก้ skill ใน `skills/` ของ repo นี้โดยตรง สำหรับตัวใหม่ให้สร้าง `skills/<ชื่อ>/SKILL.md` ตั้งค่า `name` ให้ตรงกับชื่อโฟลเดอร์ เขียน `description` ให้บอกว่างานแบบไหนควรเรียก skill แล้วเขียนขั้นตอนเป็น Markdown ถ้ามีตัวอย่างหรือเอกสารอ้างอิง ให้เก็บไว้ในโฟลเดอร์ของ skill และลิงก์ด้วยพาธสัมพัทธ์ เพิ่มชื่อในตารางด้านบน แล้วลองติดตั้งจากสำเนาในเครื่องก่อนเผยแพร่ [ตัวอย่าง SKILL.md](skills/web-ui-design-foundation/SKILL.md) · [Agent Skills Specification](https://agentskills.io/specification)
