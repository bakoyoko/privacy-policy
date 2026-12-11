# Privacy Policy — SlipOS (TH / EN)

*Last updated: December 2026*

---

## 🇹🇭 นโยบายความเป็นส่วนตัว (ภาษาไทย)

**SlipOS** ให้ความสำคัญสูงสุดกับความเป็นส่วนตัวทางการเงินของคุณ แอปถูกออกแบบมาให้ทำงานแบบ **100% On-Device (บนเครื่องของคุณเท่านั้น)**

### 1. ข้อมูลที่เราไม่ได้เก็บและไม่ได้ส่งออก
- SlipOS **ไม่มี** ระบบสมัครสมาชิก **ไม่มี** การเชื่อมต่อบัญชีธนาคารโดยตรง และ **ไม่ขอ** รหัสผ่านหรือ PIN ธนาคารใดๆ
- รูปภาพสลิป ข้อความจาก OCR รายการรายรับ–รายจ่าย ยอดบัตรเครดิต และการวิเคราะห์จาก AI ทั้งหมด **ประมวลผลและจัดเก็บบนเครื่อง iPhone ของคุณเท่านั้น**
- ผู้พัฒนา **ไม่สามารถเข้าถึง** ดู หรืออ่านข้อมูลทางการเงินของคุณได้
- **ไม่มี** โฆษณา **ไม่มี** SDK ติดตามพฤติกรรมผู้ใช้ (Third-Party Analytics / Trackers) และ **ไม่มี** การขายข้อมูลให้บุคคลที่สาม

### 2. การใช้สิทธิ์เข้าถึงของระบบ (Permissions)
- **คลังรูปภาพ (Photo Library):** ใช้เฉพาะเพื่ออ่านรูปภาพสลิปโอนเงินหรือใบเสร็จในเครื่องของคุณ แล้วประมวลผลด้วย Apple Vision OCR บนตัวเครื่อง ไม่มีการอัปโหลดรูปภาพออกไปยังเซิร์ฟเวอร์ภายนอก
- **การแจ้งเตือน (Notifications):** ใช้เฉพาะเพื่อแจ้งเตือนผลสรุปการสแกนสลิปในเครื่อง (Local Notification) จากการทำงานอัตโนมัติที่คุณตั้งค่าไว้
- **Face ID / รหัสผ่านเครื่อง:** ใช้เพื่อล็อกการเข้าถึงแอปบนเครื่องของคุณเท่านั้น ข้อมูลชีวมิติจัดการโดยระบบ iOS โดยตรง
- **เครือข่ายท้องถิ่น (Local Network — ตัวเลือกเสริม):** ใช้เฉพาะกรณีที่คุณเปิดใช้งานฟีเจอร์ซิงก์กับเซิร์ฟเวอร์ส่วนตัว (Self-Hosted) บนเครือข่ายของคุณเองเท่านั้น

### 3. การซิงก์ข้อมูลผ่าน iCloud (CloudKit)
- หากคุณเปิดใช้งาน iCloud Sync ข้อมูลจะถูกจัดเก็บไว้ใน **Private iCloud Database** ภายใต้บัญชี Apple ID ของคุณเอง โดยอยู่ภายใต้นโยบายความปลอดภัยและการเข้ารหัสของ Apple ผู้พัฒนาไม่สามารถเข้าถึงข้อมูลใน Private Database ของคุณได้

### 4. การติดต่อผู้พัฒนา
หากมีคำถามเกี่ยวกับนโยบายความเป็นส่วนตัว สามารถติดต่อได้ที่: `[your-email@example.com]`

---

## 🇬🇧 Privacy Policy (English)

**SlipOS** is built around a strict **100% On-Device Privacy** architecture. Your financial records belong solely to you.

### 1. Data We Do Not Collect
- SlipOS does **not** require user accounts, **does not** connect to banking APIs, and **never** asks for bank passwords or PINs.
- All slip OCR (via Apple Vision), expense categorization, credit card tracking, and On-Device AI insights run **exclusively on your iPhone**.
- The developer has **zero access** to your financial data or slip images.
- SlipOS contains **no advertisements**, **no third-party analytics or tracking SDKs**, and **never** sells or shares your data.

### 2. Device Permissions Explained
- **Photo Library Access:** Used strictly on-device to scan saved transfer slip images with Apple Vision OCR. Images are never uploaded to external servers.
- **Notifications:** Used only for local scan status notifications triggered on your device.
- **Face ID / Device Passcode:** Used exclusively to lock app access locally via standard iOS authentication APIs.
- **Local Network (Optional):** Used only if you explicitly configure optional sync with your own self-hosted server on your local network.

### 3. Private iCloud Sync (CloudKit)
- When enabled, your data syncs strictly through your personal **Private iCloud Database** tied to your Apple ID, protected by Apple's iCloud security. The developer cannot read or access your Private iCloud data.

### 4. Contact
If you have any questions about this Privacy Policy, please contact: `[your-email@example.com]`
