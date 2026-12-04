# Reference: ตัวอย่างรายงาน Finding (Full Mode)

สมมติ Contract กำหนดว่า: "หากไม่มีข้อมูล ให้แจ้งว่าไม่มีข้อมูล ไม่แสดงค่าตัวเลข"

โค้ดที่ตรวจ:

```javascript
function average(numbers) {
  const total = numbers.reduce((sum, n) => sum + n, 0);
  return total / numbers.length;
}
```

---

### BUG-001: อาร์เรย์ว่างทำให้คืน `NaN` แทนสถานะไม่มีข้อมูล

- **สถานะ:** Confirmed (Static proof)
- **Severity:** Medium (ในบริบทตัวอย่างนี้)
- **Confidence:** High
- **ตำแหน่ง:** ฟังก์ชัน `average`
- **Expected:** แยกสถานะไม่มีข้อมูลออกจากค่าตัวเลข (อ้างอิงจาก Contract ที่กำหนด)
- **Actual / Predicted:** `average([])` คืนค่า `NaN` จากการคำนวณ `0 / 0`
- **Trigger:** เรียก `average` ด้วยอาร์เรย์ว่าง `[]`
- **Evidence:** `numbers.reduce(..., 0)` คืน `0` และ `numbers.length` เป็น `0` โดยไม่มี Guard ก่อนหาร
- **Causal Chain:** Input `[]` → `total = 0`, `length = 0` → คำนวณ `0 / 0` → คืน `NaN` แทนสถานะไม่มีข้อมูล
- **Impact:** ส่วนแสดงผลหรือผู้เรียกใช้งานอาจแสดง `NaN` ให้ผู้ใช้ หรือนำไปคำนวณต่อจนผลลัพธ์ปลายทางเป็น `NaN` ทั้งหมด
- **Verification:** Static proof จากนิพจน์ในฟังก์ชัน (ยังไม่ได้รัน Runtime Test)
- **Fix:** เพิ่ม Guard ตรวจสอบ `numbers.length === 0` แล้วคืนค่าที่ตกลงตาม Contract (เช่น `null`) พร้อมปรับ Caller ให้รองรับ
  ```javascript
  function average(numbers) {
    if (numbers.length === 0) {
      return null;
    }

    const total = numbers.reduce((sum, n) => sum + n, 0);
    return total / numbers.length;
  }
  ```
- **Regression Test:** (เสนอไว้ ยังไม่ได้รัน)
  ```javascript
  import assert from "node:assert/strict";

  assert.equal(average([]), null);
  assert.equal(average([0]), 0);
  assert.equal(average([10, 20, 30]), 20);
  assert.equal(average([-10, 10]), 0);
  ```
- **Remaining Uncertainty:** ยังไม่ได้ตรวจ Caller จริงว่ายอมรับ `null` หรือต้องการ Result object/Exception และยังไม่ยืนยันว่า Caller กรองสมาชิกที่ไม่ใช่ตัวเลข (`NaN`, `null`, string) ก่อนส่งเข้ามาหรือไม่
