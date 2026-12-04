# Reference: หมวดหมู่เงื่อนไขกระตุ้น (Trigger Catalog)

เลือกตรวจเฉพาะหมวดที่เกี่ยวข้องกับลักษณะของโค้ดและ Trust Boundary ที่กำลังวิเคราะห์ ไม่จำเป็นต้องไล่ครบทุกหมวดโดยไร้เหตุผล

| หมวด | ตัวอย่างเงื่อนไขกระตุ้น |
|---|---|
| ข้อมูลว่าง | `null`, `undefined`, missing field, empty string, empty collection |
| ขอบเขต | `0`, ค่าลบ, ค่าสูงสุด, off-by-one, หน้าแรก/หน้าสุดท้ายของ pagination |
| ตัวเลข | `NaN`, `Infinity`, overflow, floating-point precision, rounding, division by zero |
| ข้อความ | Unicode/grapheme, whitespace, encoding, escaping, case sensitivity |
| เวลา | timezone, DST, วันหมดอายุ, ข้ามวัน/ข้ามปี, leap year, clock skew |
| สถานะ | ยังไม่เริ่มต้น (uninitialized), ถูกลบแล้ว (soft-deleted), ปิดแล้ว, cache หมดอายุ |
| การทำงานพร้อมกัน | lost update, race condition, double-submit, request ซ้อน |
| ลำดับเหตุการณ์ | response กลับมาสลับลำดับ, event ซ้ำ (idempotency), event มาช้า/หาย |
| ระบบภายนอก | timeout, partial failure, rate limit, malformed response, connection reset |
| ทรัพยากร | connection/file handle รั่ว, unbounded queue, memory ไม่ถูกคืน |
| สิทธิ์ | ขาด authentication, ตรวจ owner/tenant ไม่ครบ (IDOR), privilege escalation |
| การลองใหม่ | retry แล้วเกิดผลธุรกิจซ้ำ, retry ไม่สิ้นสุด, ไม่มี backoff |
| การตั้งค่า | environment variable หาย, default ต่างกันระหว่าง dev/prod, feature flag ค้าง |
| การจัดเก็บ | transaction ไม่ครบ, partial commit, stale read, isolation level, schema mismatch |
