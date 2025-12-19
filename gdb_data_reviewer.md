---
tags:
  - Arcpy
  - GIS
  - GDB
publication_date: 2025-11-18
version: "1.0.2"
---
## gdb_data_reviewer.py
สำหรับตรวจสอบรูปแบบข้อมูลที่อยู่ในฟีเจอร์คลาสต่าง ๆ

โดยตรรกะที่ใช้ในการตรวจสอบนี้ อ่านได้ที่ [Logic_For_GDB_Data_Standard](https://github.com/ApiratRepublic/PVSD/wiki/Logic_For_GDB_Data_Standard)

## สิ่งที่ต้องมี
ไพธอนสคริปต์นี้ ผู้ใช้ต้องติดตั้ง Arcpy และมี licence ArcGIS Pro

## การตั้งค่า

gdb ทั้งหมด เก็บไว้ใน root directory เดียวกัน

ROOT_DIR
   ├── 10_กรุงเทพ

   │   ├── GDB_10_1

   │   │   ├── data.gdb

   │   ├── GDB_10_2

   │   │   ├── data.gdb

   │   ├── GDB_10_3

   │   │   ├── data.gdb


ใช้รูปแบบนี้ เพราะในรายงานจะใช้ชื่อจังหวัดจากชื่อโฟลเดอร์


-	ค่าที่ต้องกำหนดในตอนต้นของไฟล์
	-	ROOT_DIR = ที่รวมไฟล์ GDB
	-	REPORT_ROOT = ที่เก็บรายงานผลเป็นเอ็กเซล (รายละเอียดสิ่งที่ไม่ตรงมาตรฐาน)
	-	OVERLAP_ROOT = ที่เก็บไฟล์ผลการตรวจสอบทับซ้อน
	-	SUMMARY_EXCEL_PATH = ใส่พาร์ธไฟล์เอ็กเซลสรุปรายงานรวม

ROOT_DIR: ที่เก็บ GDB ทั้งหมด ภายในควรกำหนดโครงสร้างโฟลเดอร์ให้เหมือนกัน 
ใช้ขีดกลาง "-" หรือ ขีดล่าง "_" คั่นระหว่างรหัสจังหวัดกับชื่อจังหวัด (เพราะง่ายต่อการแยกชื่อจังหวัดตอนทำรายงาน)

## วิธีการใช้งาน
1. ดาวน์โหลดสคริปต์  [gdb_data_reviewer.py](https://github.com/ApiratRepublic/PVSD/blob/main/gdb_data_reviewer.py)
2. แก้ไข Path ที่จำเป็นในสคริปต์ให้เรียบร้อย
3. เปิด Python Command Prompt (คลิกที่เมนู หรือ search)
4. พิมพ์ python ต่อด้วย full path ที่เก็บสคริปต์ ตัวอย่าง python D:\ApiratRepublic\WarRoom\gdb_data_reviewer.py


## Version History

### 1.0.2
เพิ่มค่า TD_RP3 เป็น 9 (เดิมมีถึง 8) และถ้าเป็น 9 ไม่ต้องตรวจสอบเงื่อนไขอื่น

### 1.0.1 
- ปรับปรุงรายงาน ERRORS ของแต่ละ gdb ให้แยกชีตตามฟีเจอร์คลาส
- เพิ่มเงื่อนไข ตรวจสอบ STREET_NAME - STREET_CODE แบบ  1to1 เฉพาะใน BRACH_CODE เดียวกัน 

### 1.0
ตรวจสอบตามเงื่อนไขมาตรฐานข้อมูล กองมาตรฐานฯ เวอร์ชัน 4 (2025-10-30)