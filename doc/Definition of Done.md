## Definition of Done

Issue หรือ User Story จะถือว่า Done เมื่อผ่านทุกข้อด้านล่าง 

| หมวด | เงื่อนไขที่ต้องผ่าน |
|---|---|
| Acceptance Criteria | ทุกข้อใน Acceptance Criteria ของ Issue ผ่าน และ Product Owner ตรวจรับแล้ว |
| Code Review | เปลี่ยนแปลงผ่าน Pull Request และมีสมาชิกทีมตรวจสอบ (approve) อย่างน้อย 1 คน |
| CI | CI (build และ test) ผ่านก่อนรวมเข้า `main` |
| Automated Tests | มี Automated Test สำหรับฟีเจอร์นั้น และผ่านทั้งหมด |
| Staging | Deploy ไปยัง Staging แล้ว และ Smoke Test ผ่าน |
| เอกสาร | ปรับเอกสารที่เกี่ยวข้องให้เป็นปัจจุบัน (เช่น README, API doc, PRD) |
| ความปลอดภัยของข้อมูล | ไม่บันทึก Secrets หรือข้อมูลส่วนบุคคลจริงใน Repository ใช้ข้อมูลจำลองเท่านั้น |

### Checklist 

```markdown
- [ ] ผ่าน Acceptance Criteria ครบทุกข้อ
- [ ] มีคนตรวจ Code Review อย่างน้อย 1 คน
- [ ] CI ผ่าน (build และ test)
- [ ] Automated Tests ผ่าน
- [ ] Deploy ไป Staging และ Smoke Test ผ่านแล้ว
- [ ] ปรับเอกสารที่เกี่ยวข้องแล้ว
- [ ] ไม่มี Secrets หรือข้อมูลส่วนบุคคลจริงใน Repository
```