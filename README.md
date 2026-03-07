# 🧮 Hanoi & N-Queen Problem
โปรแกรม visualize การแก้ปัญหา **Tower of Hanoi** และ **N-Queen Problem** ด้วย Python + Streamlit — วิชา Algorithm
## เกี่ยวกับโปรเจกต์
โปรเจกต์นี้แสดงขั้นตอนการแก้ปัญหา Classic Algorithm 2 ตัว ผ่าน web UI ที่ใช้งานง่าย
- **Tower of Hanoi** — แสดง step-by-step การย้ายจาน พร้อม animation
- **N-Queen Problem** — แสดงการวางราชินี N ตัวบนกระดาน N×N โดยไม่โจมตีกัน
## Requirements
```bash
pip install streamlit
```
## การรันโปรแกรม
```bash
# รัน Tower of Hanoi
streamlit run HanoiProblem.py
# รัน N-Queen Problem
streamlit run nQueenProblem.py
```
จากนั้นเปิด browser ที่ `http://localhost:8501`
## ไฟล์ในโปรเจกต์
| ไฟล์ | คำอธิบาย |
|------|----------|
| `HanoiProblem.py` | Tower of Hanoi visualizer |
| `nQueenProblem.py` | N-Queen Problem solver & visualizer |
| `README.md` | เอกสารโปรเจกต์ |
## เกี่ยวกับ Algorithm
**Tower of Hanoi:** ปัญหาที่ต้องย้ายจาน N ชั้นจากเสาต้นทางไปยังเสาปลายทาง โดยใช้เสากลางช่วย และจานที่ใหญ่กว่าห้ามทับบนจานที่เล็กกว่า — complexity O(2ⁿ)
**N-Queen Problem:** ปัญหาที่ต้องวางราชินี N ตัวบนกระดานหมากรุก N×N โดยไม่มีราชินีใดโจมตีกันในแถว คอลัมน์ และแนวทแยง — แก้ด้วย Backtracking
## Tech Stack
- Python 100%
- Streamlit (Web UI)
## ผู้พัฒนา
- [pls2s](https://github.com/pls2s) — Peerawoot Nutkerd
