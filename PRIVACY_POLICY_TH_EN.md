# Privacy Policy — SlipOS (TH / EN)

*Last updated: December 11, 2026*

---

## 🇹🇭 นโยบายความเป็นส่วนตัว (ภาษาไทย)

**SlipOS** ออกแบบด้วยสถาปัตยกรรมแบบ **Local-First (ประมวลผลบนเครื่องเป็นหลัก)** เพื่อความชัดเจนและความโปร่งใส นโยบายนี้แยกอธิบายชัดเจนระหว่าง **1) สิ่งที่ประมวลผลและอยู่บนเครื่องของคุณเสมอ** และ **2) ข้อมูลที่ออกจากเครื่องเฉพาะเมื่อคุณเปิดใช้งาน Sync ด้วยตัวเอง**

### 1. สิ่งที่ประมวลผลและอยู่บนเครื่องของคุณเสมอ (ไม่มีการส่งออก)
- **รูปภาพสลิปและคลังรูปภาพ:** การอ่านสลิปด้วย Apple Vision OCR และการถอดรหัส BOT Mini-QR ทำงาน **บนเครื่อง iPhone ของคุณ 100%** ไฟล์รูปภาพต้นฉบับจะ **ไม่ถูกอัปโหลด** ไปยัง iCloud ของแอปหรือเซิร์ฟเวอร์ภายนอกใดๆ
- **การจัดหมวดหมู่ การคำนวณบัตรเครดิต และการวิเคราะห์ด้วย AI:** ตรรกะจัดหมวดหมู่ การจับคู่รายการบัตรเครดิต/ผ่อนชำระ และการวิเคราะห์สุขภาพการเงินด้วย AI ประมวลผลทั้งหมด **บนตัวเครื่องของคุณเอง (On-Device)** ไม่ส่งข้อมูลไปถาม External AI API
- **ข้อมูลลับบนเครื่อง (Local iOS Keychain):** รหัสผ่าน App Lock PIN (Salted SHA-256), หมายเลข PromptPay ของคุณ และ API Token จะถูกเก็บอย่างปลอดภัยใน **iOS Keychain บนเครื่องเท่านั้น**
- **โหมดเริ่มต้น (Local Mode):** โดยค่าเริ่มต้น ข้อมูลบัญชีรายรับ–รายจ่ายทั้งหมดจะเก็บอยู่เฉพาะในเครื่องของคุณเท่านั้น ไม่มีข้อมูลใดถูกส่งออกนอกอุปกรณ์

### 2. ข้อมูลที่ออกจากเครื่องเฉพาะเมื่อคุณเลือกเปิด Sync (Opt-In Only)
ฟีเจอร์ซิงก์ปิดเป็นค่าเริ่มต้น หรือทำงานเฉพาะเมื่อคุณเลือกเปิดใช้งานด้วยตัวเอง มี 2 ช่องทางให้เลือก:

- **ก) Private iCloud Sync (CloudKit):**
  - เมื่อคุณเปิดใช้โหมด iCloud แอปจะซิงก์ข้อมูลบันทึกทางการเงินในรูปแบบโครงสร้างข้อมูล (**รายการธุรกรรม, ชื่อบัญชีและเลขท้าย 4 หลัก/คำเรียก, หมวดหมู่, กฎจำชื่อร้าน, งบประมาณ, แผนผ่อนชำระ, การตั้งค่าแอป, รายการที่ลบ และ Log ข้อความดิบจากการสแกนสำหรับ Re-parse**) ไปยัง **Private iCloud Database (`iCloud.com.bakoyoko.slipos`)** ภายใต้บัญชี Apple ID ของคุณเองโดยตรง
  - ข้อมูลนี้อยู่ภายใต้การเข้ารหัสและความปลอดภัยของ Apple **ผู้พัฒนาไม่สามารถเข้าถึง อ่าน หรือดูข้อมูลใน Private iCloud Database ของคุณได้**
- **ข) Self-Hosted Server Sync (ตัวเลือกสำหรับผู้ใช้สายเทคนิค):**
  - หากคุณกรอก Server URL (`https://`) และ API Token เพื่อเชื่อมต่อกับ **เซิร์ฟเวอร์ส่วนตัวของคุณเอง** แอปจะส่งข้อมูลบันทึกทางการเงินชุดเดียวกันผ่าน HTTPS ไปยังเซิร์ฟเวอร์ที่คุณระบุและควบคุมเองโดยตรง (สำหรับ Widget โหมด Remote จะดึงเฉพาะยอดสรุปรายรับ-รายจ่ายและงบประมาณเท่านั้น)

### 3. สิ่งที่ผู้พัฒนาไม่เคยทำ
- **ไม่มีเซิร์ฟเวอร์กลางของผู้พัฒนา** ไม่เก็บข้อมูลลูกค้าไว้บนเซิร์ฟเวอร์ของเรา
- **ไม่มี** การเชื่อมต่อ Bank API **ไม่ขอ** รหัสผ่านหรือ PIN ธนาคาร
- **ไม่มี** โฆษณา **ไม่มี** SDK ติดตามพฤติกรรม (Analytics / Trackers) และ **ไม่มี** การขายข้อมูลให้บุคคลที่สาม

### 4. การใช้สิทธิ์เข้าถึงของระบบ (Permissions)
- **คลังรูปภาพ (Photo Library):** ใช้เฉพาะเพื่ออ่านรูปภาพสลิปในเครื่องของคุณด้วย Apple Vision OCR (รูปภาพไม่ออกจากเครื่อง)
- **การแจ้งเตือน (Notifications):** ใช้เฉพาะเพื่อแจ้งเตือนผลสรุปการสแกนสลิปและแจ้งเตือนวันครบกำหนดบัตรเครดิตในเครื่องของคุณ (Local Notification)
- **Face ID / รหัสผ่านเครื่อง:** ใช้ล็อกการเข้าถึงแอปบนเครื่องของคุณผ่านระบบความปลอดภัยมาตรฐานของ iOS
- **เครือข่ายท้องถิ่น (Local Network — ตัวเลือกเสริม):** ใช้เฉพาะกรณีที่คุณตั้งค่าเชื่อมต่อกับเซิร์ฟเวอร์ส่วนตัว (Self-Hosted) ในเครือข่ายของคุณเองเท่านั้น

### 5. การติดต่อผู้พัฒนา
หากมีคำถามเกี่ยวกับนโยบายความเป็นส่วนตัว ติดต่อได้ที่: `[your-email@example.com]`

---

## 🇬🇧 Privacy Policy (English)

**SlipOS** is built around a **Local-First Architecture**. For complete transparency, this policy clearly distinguishes between **(1) what is always processed and kept strictly on your device** and **(2) what structured data leaves your device only if you explicitly enable optional sync**.

### 1. Always On-Device (Never Leaves Your iPhone)
- **Original Slip Images & Photo Library:** Image scanning via Apple Vision OCR and BOT Mini-QR decoding run **100% locally on your device**. Your original receipt/slip photos are **never uploaded** to any server or CloudKit asset.
- **Categorization, Credit Card Logic & On-Device AI Insights:** Merchant classification, card bill/installment reconciliation, and financial insights run **strictly on-device**. No data is sent to external third-party AI services.
- **Local Keychain Secrets:** Your App Lock PIN hash (salted SHA-256), PromptPay ID, and sync API tokens stay exclusively inside your device's **iOS Keychain**.
- **Default Mode (`Local Only`):** Out of the box, all financial records stay solely on your iPhone with zero network sync.

### 2. Optional Sync (Opt-In Only — What Leaves Your Device When Enabled)
Sync only transmits data if you explicitly choose one of the two optional sync modes:

- **a) Private iCloud Sync (Apple CloudKit):**
  - If enabled, SlipOS syncs your structured ledger snapshot (**transactions, account labels/masked digits, categories, merchant rules, budgets, installment plans, app preferences, deletion tombstones, and raw scan/notification text logs used for re-parsing**) directly to your personal **Apple Private iCloud Database (`iCloud.com.bakoyoko.slipos`)** tied to your Apple ID.
  - This data is protected by Apple's iCloud security. **The developer has zero access to your Private iCloud Database.**
- **b) Self-Hosted Server Sync (Optional Advanced Feature, Disabled by Default):**
  - Only if you explicitly enter your own HTTPS server URL and API token does SlipOS transmit that same structured ledger snapshot over HTTPS strictly to the server you own and operate. (Remote Widget mode fetches only aggregated spending/budget summary figures.)

### 3. What We Never Collect or Do
- **No developer-operated servers** storing your financial records.
- **No banking API connections**, and SlipOS **never** asks for bank logins, passwords, or PINs.
- **No advertisements**, **no third-party analytics or tracking SDKs**, and **no data selling**.

### 4. Device Permissions Explained
- **Photo Library Access:** Used strictly on-device to scan saved transfer slip images with Apple Vision OCR. Images never leave your device.
- **Notifications:** Used solely for local scan status notifications and upcoming card due-date reminders generated on your device.
- **Face ID / Device Passcode:** Used locally to protect app access via standard iOS authentication APIs.
- **Local Network (Optional):** Used only if you explicitly configure optional sync with your own self-hosted server on your local network.

### 5. Contact
If you have any questions about this Privacy Policy, please contact: `[your-email@example.com]`
