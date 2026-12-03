# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายทัศไนย พันธุมาศ (รหัสนักศึกษา 6814952004)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ```

## ผลการทดสอบการทำงาน

### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1920" height="1080" alt="Screenshot 2026-12-03 101250" src="https://github.com/user-attachments/assets/13c980f0-547b-475c-ab58-07b28cd996ec" />

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1920" height="1080" alt="Screenshot 2026-12-03 101135" src="https://github.com/user-attachments/assets/a0883c8b-586a-4084-ad8e-8c53ae519060" />
