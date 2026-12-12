<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1a1b27,100:3399FF&height=200&section=header&text=Omar%20Al-Barakeh&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20Developer%20%7C%20ERP%20Systems%20%7C%20React%20%7C%20NestJS&descAlignY=58&descSize=18&descColor=99ccff&animation=fadeIn" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=3399FF&center=true&vCenter=true&width=600&height=45&lines=Building+a+full+ERP+system;Accounting+%7C+Inventory+%7C+Sales+%7C+HR;E-commerce+%26+Company+Profiles;React+%2B+NestJS+%2B+PostgreSQL;Flutter+Mobile+Developer" alt="Typing SVG" />
</div>

<br/>

<div align="center">
  <a href="https://linkedin.com/in/omar-albarakeh">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/>
  </a>&nbsp;
  <a href="https://fb.com/omar.barakeh.967">
    <img src="https://img.shields.io/badge/Facebook-1877F2?style=flat-square&logo=facebook&logoColor=white"/>
  </a>&nbsp;
  <a href="https://www.hackerrank.com/omarbarakeh20002">
    <img src="https://img.shields.io/badge/HackerRank-2EC866?style=flat-square&logo=hackerrank&logoColor=white"/>
  </a>&nbsp;
  <a href="mailto:omaralbarakeh2@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white"/>
  </a>
</div>

<br/>

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=omar-albarakeh&label=Profile+Views&color=3399FF&style=flat-square" />
  &nbsp;
  <img src="https://img.shields.io/github/followers/omar-albarakeh?label=Followers&style=flat-square&color=3399FF" />
</div>

---

<img align="right" src="https://user-images.githubusercontent.com/74038190/229223263-cf2e4b07-2615-4f87-9c38-e37600f8381a.gif" width="360"/>

###  About Me

I'm a full-stack developer building **ERP systems** that bring a company's finance, stock, sales and people into one place. I care about **user-friendly** interfaces and robust, scalable architectures.

<br/>

-  &nbsp;**Building:** A full ERP system with e-commerce and company profiles
-  &nbsp;**Learning:** Advanced System Design & Scalable Architectures
-  &nbsp;**Ask me about:** ERP modules, React, NestJS, TypeScript, PostgreSQL
-  &nbsp;**Reach me:** omaralbarakeh2@gmail.com
-  &nbsp;**Fun fact:** I love turning complex problems into simple, elegant code

<br clear="both"/>

---

###  Currently Building: ERP System

One platform to run a business, with a web app for daily operations and a Flutter app for work on the go.

| Module | Scope |
| --- | --- |
| **Accounting & Finance** | Chart of accounts, journal entries, payables, receivables, financial reports |
| **Inventory & Purchasing** | Products, warehouses, stock movements, suppliers, purchase orders |
| **Sales, Invoicing & CRM** | Leads, customers, quotations, sales orders, invoices |
| **HR & Payroll** | Employees, attendance, leave, payroll |
| **E-commerce** | Online store connected to the same products, stock and orders |
| **Company Profiles** | Company information, branding and public profile pages |

```mermaid
flowchart TB
    subgraph Clients
        subgraph Web["Web app: React + Vite"]
            ERP["ERP dashboard"]
            Store["E-commerce store"]
            Profiles["Company profiles"]
        end
        Mobile["Mobile app: Flutter"]
    end

    subgraph VPS["Ubuntu VPS"]
        Nginx["Nginx"]
        Static["React build files"]
        API["NestJS API"]
        Redis[("Redis cache")]
        Prisma["Prisma ORM"]
        DB[("PostgreSQL")]
    end

    Web -->|"HTTPS"| Nginx
    Mobile -->|"HTTPS /api"| Nginx
    Nginx -->|"serves web pages"| Static
    Nginx -->|"proxies /api"| API
    API -->|"1. check cache"| Redis
    API -->|"2. on cache miss, or to write"| Prisma
    Prisma --> DB
```

| Layer | Technology |
| --- | --- |
| **Web** | React, Vite |
| **Mobile** | Flutter, Dart |
| **Backend** | NestJS, Prisma |
| **Database & Caching** | PostgreSQL, Redis |
| **Deployment** | Docker, Nginx, Ubuntu VPS |

---

###  Tech Stack

<div align="center">

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Backend & Database**

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Mobile**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

**Tools & DevOps**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VS Code](https://img.shields.io/badge/VS_Code-0078D4?style=for-the-badge&logo=visual%20studio%20code&logoColor=white)

</div>

---

###  GitHub Statistics

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=omar-albarakeh&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&title_color=3399FF" height="160em"/>
</div>

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=omar-albarakeh&theme=tokyonight" height="160em"/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=omar-albarakeh&theme=tokyonight" height="160em"/>
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=omar-albarakeh&theme=tokyo-night&hide_border=true&color=3399FF&line=3399FF&point=FFFFFF" />
</div>


###  Contribution Snake

<div align="center">
  <img src="https://raw.githubusercontent.com/omar-albarakeh/omar-albarakeh/output/github-contribution-grid-snake-dark.svg" alt="Snake animation" />
</div>

---

<div align="center">
  <img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="700"/>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" />
</div>
