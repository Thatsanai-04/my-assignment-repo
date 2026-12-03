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
![Server Online](<img width="1920" height="1080" alt="Screenshot 2026-12-03 101250" src="https://github.com/user-attachments/assets/ef260e68-9d9c-4c24-bfd0-89ac0310bccd" />)

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
![Server Offline](<img width="1920" height="1080" alt="Screenshot 2026-12-03 101135" src="https://github.com/user-attachments/assets/d71c241f-c3b1-48d6-a238-de133cc4604e" />)