# Student-E-Project
A student project management and preparation system for the Faculty of Engineering, Chiang Mai University. Developed by Team Meow for 261361 Software Engineering (2/2026).
โครงงานรายวิชา 261361 Software Engineering มหาวิทยาลัยเชียงใหม่ (ภาคเรียนที่ 2/2569) ทีม Meow

## Links

| About | Links|
|---|---|
| Product backlog | [Project board](https://github.com/orgs/TeamMeow-StudentEProject/projects/1) |
| Notion | [Notion](https://heady-vulcanodon-6b0.notion.site/Student-E-Project-6a000c857e46825fb07f81010a1c7f05?pvs=143) |
| Docs | [docs](https://github.com/TeamMeow-StudentEProject/Student_E_Project/tree/main/doc) (PRD, proposal) |

## Team

| Student ID | Name | Scrum Role | Main Area | GitHub |
|---|---|---|---|---|
| 660612144 | ณัฐวัตร อิธิตา | Product Owner | Product / BA | [@namnueatechtitan](https://github.com/namnueatechtitan) |
| 670610714 | เบญญพร อุดมศิลปทรัพย์ | Scrum Master | Scrum | [@Baankongpeetumna](https://github.com/Baankongpeetumna) |
| 670610728 | วรชัย ทวีธนามงคล | Developer | Backend | [@woracha1](https://github.com/woracha1) |
| 670610688 | ณัฏฐ์ชญา ด้วงผาง | Developer | QA / Testing | [@9nattch](https://github.com/9nattch) |
| 660612145 | ณัฐสธน พันธุ์อำพัน | Developer | Backend | [@Natsathon](https://github.com/Natsathon) |
| 660612140 | ชนะชัย ชำนาญหมอ | Developer | Backend | [@DAVIESBACK](https://github.com/DAVIESBACK) |
| 670610740 | สิรวิชญ์ อริยวัฒนาวงศ์ | Developer | Frontend / UX / UI | [@sirawit](https://github.com/sirawit-git) |

**Client:** พี่กอ เจ้าหน้าที่ธุรการ คณะวิศวกรรมศาสตร์ มหาวิทยาลัยเชียงใหม่
**Client / TA contact:** TA กัญญาวีย์ ศรีแท่นแก้ว
**Advisor:** Asst. Prof. Lachana Ramingwong

## Release plan

| Sprint | Dates | Milestone |
|---|---|---|
| 0 | 21–27 Dec 2026 | Proposal, team setup, GitHub repo |
| 1 | 28 Dec 2026 – 10 Jan 2027 | Internal mini demo |
| 2 | 25 Jan – 7 Feb 2027 | Release 1: Client demo |
| 3 | 8–21 Feb 2027 | Internal mini demo |
| 4 | 22 Feb – 7 Mar 2027 | Release 2: Client demo + public demo day |

หยุดทำ Sprint ช่วง Reading and Midterm Period (11–24 Jan 2027)

## Tech stack

| ส่วน | เทคโนโลยี | หมายเหตุ |
|---|---|---|
| Database | PostgreSQL, Prisma | Prisma เป็นตัวกลางให้ Backend (Node.js / TypeScript) คุยกับฐานข้อมูลผ่าน TypeScript และสร้างตารางผ่านระบบ Migration |
| Database tools | Docker Desktop, DBeaver | รันฐานข้อมูลใน container และใช้ดูข้อมูล |
| Backend | Express.js, TypeScript | ทดสอบ API ด้วย Postman หรือ Insomnia (เลือกตามความถนัด) |
| Frontend | React, Vite, Tailwind CSS | |
| Testing | Jest + Supertest, Cypress | Jest + Supertest ทดสอบ Backend, Cypress ทดสอบ Frontend (E2E) |
| Deploy | Docker Hub, GitHub Actions, SSH | ดูหัวข้อ Deploy ด้านล่าง |
| Collaboration | GitHub Projects, GitHub Organization | แบ่งงานและเก็บโค้ดแต่ละส่วน |
| Design | FigJam, Figma | FigJam สำหรับ User flow, Figma สำหรับ UX/UI |

แพ็กเกจเสริมของ Backend:

| Package | หน้าที่ |
|---|---|
| helmet | ตั้งค่า HTTP response header เริ่มต้นเพื่อความปลอดภัย |
| cors | เปิดใช้ Cross-origin resource sharing (CORS) |
| morgan | บันทึก HTTP request log |
| debug | เครื่องมือ debug |
| nodemon | รีสตาร์ทเซิร์ฟเวอร์อัตโนมัติระหว่างพัฒนา |

### Deploy

1. GitHub Actions build image ของ frontend และ backend (CI/CD)
2. push image ขึ้น Docker Hub
3. SSH เข้าเซิร์ฟเวอร์ที่เช่าไว้ แล้ว pull image จาก Docker Hub มารันบน container

## How we work

1. เลือก Issue จาก [Project board](https://github.com/orgs/TeamMeow-StudentEProject/projects/1) แล้วสร้าง branch จาก `main`
2. เปิด Pull Request และกรอก checklist ให้ครบ
3. CI ต้องผ่าน และต้องมีเพื่อนในทีม approve อย่างน้อย 1 คน
4. Merge เข้า `main` แล้ว deploy ไป staging (เริ่มตั้งแต่ Sprint 0)

กฎของทีม:

- ประชุมวางแผนและทบทวนทุก Sprint, Stand-up อย่างน้อย 2 ครั้งต่อสัปดาห์ ครั้งละ 15 นาที
- ตอบข้อความภายใน 24 ชั่วโมง
- ไม่บันทึก Secrets หรือข้อมูลส่วนบุคคลจริงใน repo ใช้ข้อมูลจำลองเท่านั้น

### Definition of Done

- [ ] ผ่าน Acceptance Criteria
- [ ] Code Review อย่างน้อย 1 คน
- [ ] CI และ Automated Tests ผ่าน
- [ ] Deploy ไป Staging และ Smoke Test ผ่าน
- [ ] ปรับเอกสารที่เกี่ยวข้องแล้ว
- [ ] ไม่มี Secrets หรือข้อมูลส่วนบุคคลจริงใน repo

