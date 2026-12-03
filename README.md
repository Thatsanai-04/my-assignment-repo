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
![Server Online](docs/screenshots/dashboard-online.png)

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
![Server Offline](docs/screenshots/dashboard-offline.png)