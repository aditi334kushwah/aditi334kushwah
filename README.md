from pathlib import Path

content = r'''# Hi, I'm Aditi Kushwah 👋

### Full Stack Developer | Python · Django · Next.js · React

I build responsive web applications, REST APIs, and practical digital products.

[![GitHub](https://img.shields.io/badge/GitHub-aditi334kushwah-181717?style=for-the-badge&logo=github)](https://github.com/aditi334kushwah)
[![RightCareSolutions](https://img.shields.io/badge/Live_Project-RightCareSolutions-1E3A8A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rightcaresolutions.in/)

---

## About Me

I'm an MCA (Integrated) student focused on full-stack web development. I enjoy turning ideas into useful web applications and learning how frontend, backend, APIs, and databases work together.

- 💻 Interested in building end-to-end web applications.
- 🌱 Currently strengthening my skills in Python, Django REST Framework, Next.js, and TypeScript.
- 🔌 Interested in REST API development, authentication, and database design.
- 🧩 Practicing data structures and algorithms with Python.
- 🎯 Working toward a Full Stack Developer / Software Engineer role.

---

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Frontend**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Backend & Data**

![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/Django_REST_Framework-A30000?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Tools & Workflow**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

## Featured Projects

### 1. Mailvora — Email Marketing SaaS

A full-stack email marketing application focused on contact management, email campaigns, and campaign workflows.

- Contact management and CSV import
- Authentication with access and refresh tokens
- Campaign and email workflow development

**Tech:** Next.js, TypeScript, Django REST Framework, PostgreSQL, Celery, Redis

[View repository](https://github.com/aditi334kushwah/Mailvora)

### 2. TripNova — Travel Booking Platform

A travel website with destination/package discovery and booking-related user flows.

- Travel package and detail pages
- User authentication and booking workflow
- Payment integration in test mode

**Tech:** Next.js, Django REST Framework, PostgreSQL

[View repository](https://github.com/aditi334kushwah/travellingwebsite)

### 3. RightCareSolutions — Academic Research Support Platform

A live platform for academic research mentoring and publication support for scholars, faculty, and researchers.

- Responsive interface with light and dark themes
- Research and publication service pages
- Enquiry and career forms integrated with Formspree
- Technical SEO setup, including sitemap, robots rules, metadata, canonical URLs, and structured data

**Tech:** Next.js App Router, TypeScript, Tailwind CSS, Formspree

[Visit live website](https://rightcaresolutions.in/)

### 4. Data Structures & Algorithms with Python

A practice repository for improving problem-solving skills and preparing for technical interviews.

[View repository](https://github.com/aditi334kushwah/dsa_with_python)

---

## Currently Learning

- Advanced Django REST Framework
- Full-stack application architecture
- PostgreSQL and database optimization
- System design fundamentals
- Data structures and algorithms

---

## GitHub

![GitHub stats](https://github-readme-stats.vercel.app/api?username=aditi334kushwah&show_icons=true&hide_border=true&theme=default)

![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=aditi334kushwah&layout=compact&hide_border=true&theme=default)

---

## Connect

- **GitHub:** [@aditi334kushwah](https://github.com/aditi334kushwah)
- **Project:** [rightcaresolutions.in](https://rightcaresolutions.in/)
- **LinkedIn:** Add your LinkedIn profile URL here.

---

*Learning continuously. Building thoughtfully. Improving every day.* ✨
'''

path = Path("/mnt/data/README.md")
path.write_text(content, encoding="utf-8")
print(f"Created: {path}")
print(f"Size: {path.stat().st_size} bytes")
