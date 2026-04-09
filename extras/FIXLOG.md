# FIXLOG - Nguyễn Thị Diệu Linh

## Issue 1: Specialty Name Mismatch
**Date:** 09/04/2026  
**Severity:** High - Agent không thể tìm thấy chuyên khoa

**Problem:**
- User input: "Tim mạch" (from doctors_data.json)
- Schedule data: "Nội Tim mạch", "Khám sàng lọc tim mạch" (from schedule.json)
- Result: `get_available_slots()` dùng exact match → không tìm thấy → lỗi "not found"

**Root Cause:**
Không có consistency giữa naming conventions trong 2 data sources (doctors_data.json vs schedule.json)

**Solution:**
Thêm fuzzy matching vào `_find_matching_specialty()`:
1. Thử exact match trước
2. Nếu không, dùng `difflib.get_close_matches()` với cutoff=0.5
3. Ưu tiên specialty có doctors + slots available
4. Return first match nếu không tìm được specialty nào có slots

**Result:**
Successfully matched "Tim mạch" → "Nội Tim mạch" (92% similarity)  
Successfully displayed doctors: Lê Thị Hoa, Vũ Quốc Oai, Đỗ Xuân Chiến

---

## Issue 2: Slot Data Extraction Failed
**Date:** 09/04/2026  
**Severity:** High - Agent trả về "không có khung giờ"

**Problem:**
```python
# Old code - tìm "times" key
for time_info in date_data.get("times", []):
```
Nhưng schedule.json structure là:
```json
"slots": [{"id": "...", "time": "08:30"}, ...]  // ← "slots" chứ không phải "times"
```

**Result:**
Loop không tìm được gì → slots_list trống → suggest_appointment_options() trả về lỗi

**Solution:**
Fix key từ `"times"` → `"slots"`:
```python
for slot_info in date_data.get("slots", []):
    if isinstance(slot_info, dict) and slot_info.get("time"):
        slot_time = slot_info.get("time")
        slots_list.append({
            "date": date_text,
            "time": slot_time,
            "slot_id": slot_info.get("id")
        })
```

**Result:**
Successfully extracted slots → displayed: "08:30 (10/04 Thu 6)", "09:00 (10/04 Thu 6)", ...

---

## Issue 3: Generic Doctor Names
**Date:** 09/04/2026  
**Severity:** Medium - UX xấu, user thấy "Bác sĩ A, B, C" thay vì tên thực

**Problem:**
Agent response chỉ show:
```
1. Bác sĩ A
2. Bác sĩ B
3. Bác sĩ C
```
Không có tên thực hoặc lịch

**Root Cause:**
`handle_booking_request()` không pass available_slots vào context → LLM generate placeholder names

**Solution:**
Truyền thêm doctor names + time slots vào context:
```python
for doctor_id, doctor_info in slots_data["doctors"].items():
    for slot in doctor_info["slots"][:2]:
        time_str = slot.get("time", ...)
        date_str = slot.get("date", ...)
        available_slots.append(f"{doctor_info['name']}: {time_str} ({date_str})")

context["available_slots"] = available_slots[:6]
```

**Result:**
Agent now displays real data:
```
- Lê Thị Hoa: 08:30 (10/04 Thu 6)
- Lê Thị Hoa: 09:00 (10/04 Thu 6)
- Vũ Quốc Oai: 07:30 (10/04 Thu 6)
```

---

## Summary
| Issue | Type | Fix | Status |
|-------|------|-----|--------|
| Specialty mismatch | Data alignment | Fuzzy matching | Complete |
| Slot extraction | Parse error | Key fix ("times"→"slots") | Complete |
| Generic names | Context passing | Pass available_slots to LLM | Complete |

**Total Changes:** 3 methods modified in agent2.py  
**Lines Added:** ~45  
**Test Result:** Agent flow complete - shows real doctors + times + schedule confirmation
