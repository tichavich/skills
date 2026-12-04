# ติดตามข้อมูล UI/UX ที่เปลี่ยนได้

เมื่อคำตอบขึ้นกับรุ่น มาตรฐาน หรือผลวิจัยใหม่ ให้เปิดเฉพาะแหล่งที่ตรงกับคำถาม

| คำถาม | แหล่งที่ตรวจ |
| --- | --- |
| เกณฑ์ accessibility ข้อใดมีผล และอยู่ระดับใด | ดูรุ่นและสถานะใน [W3C WCAG Overview](https://www.w3.org/WAI/standards-guidelines/wcag/) แล้วเปิดข้อกำหนดของรุ่นเป้าหมาย สำหรับ 2.2 ดู [ประวัติการเผยแพร่](https://www.w3.org/standards/history/WCAG22/) |
| Widget ควรตอบสนองต่อคีย์บอร์ดและจัดการ focus อย่างไร | เทียบองค์ประกอบกับ [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/patterns/) ซึ่งให้ตัวอย่างพฤติกรรม แล้วทดสอบกับ browser และเทคโนโลยีช่วยเหลือที่รองรับ |
| ฟอร์มหรือ component มีแนวทางใหม่หรือมีบั๊กที่แก้แล้วหรือไม่ | ดูเหตุผลและตัวอย่างจากเจ้าของ design system เช่น [GOV.UK Error summary](https://design-system.service.gov.uk/components/error-summary/) แล้วเทียบกับรุ่นใน [GOV.UK Frontend releases](https://github.com/alphagov/govuk-frontend/releases) |
| มีหลักฐานใหม่เรื่องการค้นหา เมนู หรือพฤติกรรมผู้ใช้หรือไม่ | ค้น [บทความและงานวิจัยของ Nielsen Norman Group](https://www.nngroup.com/articles/) ดูผู้เข้าร่วม งานที่ทดสอบ และวันที่เผยแพร่ ส่วนการเดินตรวจตามหลัก usability ดู [10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) |
| ภาษาไทยตัดบรรทัดหรือแสดงเครื่องหมายได้ถูกต้องหรือไม่ | ใช้ [W3C Thai Script Resources](https://www.w3.org/TR/thai-lreq/) หาโจทย์ทดสอบ แล้วลองกับฟอนต์และ browser ของผู้ใช้จริง |
| ฟีเจอร์เว็บรองรับแค่ไหน และวัด performance ด้วยนิยามใด | เช็กความพร้อมของฟีเจอร์ที่ [Baseline](https://web.dev/baseline/) ตรวจนิยามที่ [Web Vitals](https://web.dev/articles/vitals) และการเปลี่ยนวิธีเก็บค่าของไลบรารีที่ [web-vitals changelog](https://github.com/GoogleChrome/web-vitals/blob/main/CHANGELOG.md) |

เมื่อพบความเปลี่ยนแปลง ให้ระบุ **สิ่งที่เปลี่ยน รุ่นหรือวันที่ของแหล่ง และผลต่อหน้าจอที่กำลังออกแบบ** พร้อมลิงก์ไปยังเกณฑ์ งานวิจัย หรือ release ที่รองรับโดยตรง แยกสถานะร่างออกจาก W3C Recommendation และตรวจว่ากลุ่มผู้ใช้ในงานวิจัยตรงกับกลุ่มเป้าหมาย หากเปิดแหล่งต้นทางไม่ได้ ให้ระบุว่ารุ่นหรือข้อใดยังต้องยืนยัน

ผู้ดูแล skill ตรวจรูปแบบ frontmatter และการแบ่งไฟล์ตาม [Agent Skills Specification](https://agentskills.io/specification) เมื่อแก้โครงสร้างแพ็กเกจ
