# RPG Character System (C++ OOP Lab)

## Overview

ให้พัฒนาโปรแกรมจำลอง **ระบบตัวละครในเกม RPG** โดยใช้แนวคิด **Object-Oriented Programming (OOP)** ในภาษา C++

ตัวละครแต่ละประเภทสามารถ **โจมตีศัตรู (attack)** และมี **ท่าพิเศษ (special skill)** ที่แตกต่างกัน โดยระบบต้องถูกออกแบบให้รองรับตัวละครหลายประเภทผ่าน **Inheritance และ Polymorphism**

---

## 1. Character Base Class

ให้สร้าง class `Character` ซึ่งเป็น **Abstract Class** ที่ใช้เป็น class พื้นฐานสำหรับตัวละครทุกประเภทในเกม

### Data Members

class `Character` ต้องเก็บข้อมูลพื้นฐานของตัวละครดังนี้

- `level`
- `hp`
- `attackPower`

## Constructor

ต้องมี constructor สำหรับกำหนดค่าเริ่มต้นของตัวละคร

## Methods

class นี้ต้องมี method ต่อไปนี้

#### 1. Getter / Setter

ต้องมี getter และ setter สำหรับจัดการข้อมูลของตัวละคร

#### 2. Attack

เป็น **pure virtual function**

ใช้สำหรับคำนวณความเสียหายจากการโจมตีปกติของตัวละคร

#### 3. Special Skill

เป็น **pure virtual function**

ใช้สำหรับคำนวณความเสียหายจากท่าพิเศษของตัวละคร

#### 4. Show Status

ใช้สำหรับแสดงข้อมูลสถานะของตัวละคร

---

# 2. Warrior Class

ให้สร้าง class `Warrior` ที่ **สืบทอดจาก `Character`**

Warrior เป็นตัวละครประเภท **โจมตีระยะใกล้**

## Data Members

นอกจากข้อมูลพื้นฐานจาก `Character` แล้ว `Warrior` ต้องมีข้อมูลเพิ่มเติมคือ

- `rage` กำหนดค่าเริ่มต้นตามที่ผู้ใช้ต้องการ

## Warrior Ability

### 1. Attack

- แสดงผลดาเมจที่ Warrior ทำได้ โดยดาเมจจะขึ้นอยู่กับ **attackPower**
- เพิ่มค่า rage ไป 10

### 2. Special Skill

Warrior สามารถใช้ท่าพิเศษได้

- ความเสียหายของท่าพิเศษจะเพิ่มขึ้นตามค่า **rage**
- หลังจากใช้ท่าพิเศษ ค่า **rage จะถูกรีเซ็ต**

---



# 3. Mage Class

ให้สร้าง class `Mage` ที่ **สืบทอดจาก `Character`**

Mage เป็นตัวละครที่ใช้ **เวทมนตร์** ในการโจมตี

## Data Members

นอกจากข้อมูลพื้นฐานจาก `Character` แล้ว `Mage` ต้องมีข้อมูลเพิ่มเติมดังนี้

- `mana`
- `magicPower`
กำหนดค่าเริ่มต้นตามที่ผู้ใช้ต้องการ

## Mage Ability

### 1. Attack

- การโจมตีปกติใช้ **attackPower**
- เมื่อทำการโจมตีจะ **ลดค่า mana ลง 1**

### 2. Special Skill

Mage สามารถใช้ท่าพิเศษได้

- ความเสียหายของท่าพิเศษคำนวณจาก  
  **attackPower + magicPower**
- เมื่อใช้ท่าพิเศษจะ **ลดค่า mana ลง 10**

---
