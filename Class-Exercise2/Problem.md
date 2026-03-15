# Sports Competition System (C++ OOP Lab)

## Overview

ให้พัฒนาโปรแกรม **ระบบจัดการการแข่งขันกีฬา**
ระบบประกอบด้วยประเภทกีฬาต่างๆ ที่มีวิธีการคำนวณคะแนนและการตัดสินผลที่ต่างกัน และมี Class สำหรับนักกีฬาที่สามารถลงทะเบียนเข้าแข่งในกีฬาเหล่านั้นได้

---

## 1. Sport Base Class (Abstract Class)

ให้สร้าง class `Sport` ซึ่งเป็น **Abstract Class** เพื่อเป็นต้นแบบให้กับกีฬาประเภทต่างๆ

### Data Members

* `sportName` (string): ชื่อของกีฬา
* `duration` (int): ระยะเวลาที่ใช้ในการแข่ง (นาที)

### Methods

* **Constructor**: กำหนดค่าเริ่มต้นให้กับชื่อกีฬาและระยะเวลา
* **calculateResult()**: เป็น **pure virtual function** ใช้สำหรับแสดงเกณฑ์การตัดสินหรือคำนวณผลการแข่ง
* **getSportName()**: คืนค่าชื่อกีฬา

---

## 2. Football Class (Inheritance)

ให้สร้าง class `Football` ที่ **สืบทอดจาก `Sport**`

### Data Members เพิ่มเติม

* `goals` (int): จำนวนประตูที่ทำได้

### Methods

* **calculateResult()**: ให้แสดงข้อความว่า "ชนะที่ [goals] ประตู"
* **scoreGoal()**: เพิ่มจำนวนประตูขึ้นทีละ 1

---

## 3. Badminton Class (Inheritance)

ให้สร้าง class `Badminton` ที่ **สืบทอดจาก `Sport**`

### Data Members เพิ่มเติม

* `setsWon` (int): จำนวนเซตที่ชนะ

### Methods

* **calculateResult()**: ให้แสดงข้อความว่า "ชนะ [setsWon] จาก 3 เซต"

---

## 4. Running Class (Inheritance)

ให้สร้าง class `Running` ที่ **สืบทอดจาก `Sport**`

### Data Members เพิ่มเติม

* `distance` (float): ระยะทาง (กิโลเมตร)
* `timeTaken` (float): เวลาที่ทำได้ (นาที)

### Methods

* **calculateResult()**: ให้คำนวณและแสดง "Pace: [timeTaken/distance] นาทีต่อกิโลเมตร"

---

## 5. Athlete Class (Association)

ให้สร้าง class `Athlete` เพื่อเก็บข้อมูลนักกีฬา **โดย class นี้ไม่ต้องสืบทอดจาก class ใดๆ** แต่จะมีความสัมพันธ์กับ class `Sport`

### Data Members

* `athleteName` (string): ชื่อนักกีฬา
* `assignedSport` (`Sport*`): ตัวแปร Pointer ที่ชี้ไปยังวัตถุประเภท `Sport` (เพื่อใช้ทำ Polymorphism)

### Methods

* **Constructor**: รับชื่อนักกีฬา
* **registerSport(Sport* s)**: รับ Pointer ของกีฬาที่นักกีฬาคนนั้นลงแข่งมาเก็บไว้ใน `assignedSport`
* **compete()**: แสดงชื่อนักกีฬาว่ากำลังแข่งกีฬาอะไร
* เรียกใช้ฟังก์ชัน `calculateResult()` ผ่าน Pointer `assignedSport` เพื่อแสดงผลการแข่งของกีฬานั้นๆ (Polymorphism)

---