<div align="center">
  <img src="./assets/profile-desk.gif" width="100%" alt="Photorealistic workstation with a developer seen from behind, two monitors showing code and business workflows, and a MacBook on a raised stand at the far right">

  <h1>Mohit Lalwani</h1>

  <p><strong>Full Stack Web Developer at Masys Tech Solutions</strong> · Mumbai, India</p>
  <p>I build SaaS, ERP, and e-commerce applications, from database design and API integrations to customer portals, admin dashboards, and deployment.</p>

  <p>
    <a href="https://www.linkedin.com/in/mohit-lalwani-6a588b28b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"></a>
    <a href="mailto:lalwanimohit858@gmail.com"><img src="https://img.shields.io/badge/Email-30363D?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Email Mohit"></a>
    <a href="https://github.com/mohit131415?tab=repositories"><img src="https://img.shields.io/badge/Repositories-30363D?style=flat-square&amp;logo=github&amp;logoColor=white" alt="Public repositories"></a>
  </p>

  <p><strong>20+ systems delivered</strong> · <strong>5+ e-commerce projects built</strong> · <strong>3 engineers led on an ERP used by 30+ people daily</strong></p>
  <p><a href="#selected-projects">Selected projects</a> · <a href="#project-index">Project index</a> · <a href="#technical-skills">Technical skills</a> · <a href="#github-activity">GitHub activity</a></p>
</div>

## About me

```console
mohit@macbook:~$ whoami
Mohit Lalwani · Full Stack Web Developer

mohit@macbook:~$ cat focus.txt
Business workflows · Customer portals · Admin tools
From SQL and APIs through integrations and deployment
```

## Selected projects

### Steel project correspondence workspace

**What I built** · A client and project workspace that turns correspondence and attachments into a project record staff can find later.

**Engineering detail** · The background worker proposes a filing location. Staff can change it or skip filing, and the system records who approved the final destination.

1. **Set up client records.** Staff add client contacts, projects, and tags used to match incoming mail.
2. **Sync and match correspondence.** An IMAP worker imports messages, groups replies into conversations, and suggests a client or project based on known contacts and project details.
3. **Review the suggested filing.** Staff confirm or change the project and binder folder, or skip the conversation.
4. **Archive the record.** Approved messages become PDF memos filed with their attachments in the project binder. Activity logs capture review actions, and live updates show filing progress.

**Stack** · Next.js, Express, Prisma, MySQL, IMAP, WebSockets, Docker

### Production projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Construction ERP</h4>
      <p><strong>What I built</strong> · Led three engineers delivering an ERP for 30+ daily users, covering material dispatch, stock reconciliation, and reporting.</p>
      <p><strong>Engineering detail</strong> · Transaction locking keeps dispatch and stock updates consistent when operators work concurrently.</p>
      <p><code>React</code> <code>PHP</code> <code>MySQL</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>Learning management platform</h4>
      <p><strong>What I built</strong> · A course storefront, admin console, and learner app with live classes through LiveKit.</p>
      <p><strong>Engineering detail</strong> · Checkout creates the order and enrollment in one database transaction, so both records are saved together.</p>
      <p><code>Next.js</code> <code>Express</code> <code>Prisma</code> <code>MySQL</code> <code>LiveKit</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Multi-tenant catering platform</h4>
      <p><strong>What I built</strong> · Customer and kitchen-admin portals for quotations, dispatch, payments, and expenses.</p>
      <p><strong>Engineering detail</strong> · Catalogs, order workflows, and staff permissions are scoped by organization.</p>
      <p><code>Next.js</code> <code>Express</code> <code>Prisma</code> <code>MySQL</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>Confectionery storefront</h4>
      <p><strong>What I built</strong> · A storefront, admin panel, and API with a custom box builder and courier integrations.</p>
      <p><strong>Engineering detail</strong> · Payment webhooks update orders, and package weight informs delivery pricing.</p>
      <p><code>React</code> <code>PHP</code> <code>MySQL</code> <code>Redis</code></p>
    </td>
  </tr>
</table>

## Experience

**Masys Tech Solutions · Full Stack Web Developer** · Aug 2026–Present<br>
Delivered 6+ web applications across education, catering, financial services, and business operations with Next.js, Express, Prisma, and MySQL. Built customer portals and admin dashboards with role-based permissions, including attendance, leave, and enquiry workflows, plus admissions, batch management, and fee collection.

**NN Solutions · Full Stack Developer (project-based)** · Apr 2025–Jul 2026<br>
Delivered 14+ production applications across e-commerce and accounting. Built a PHP MVC framework reused in 5+ client projects and handled integrations and deployment.

**NN Solutions · Software Developer Trainee** · Nov 2024–Mar 2025<br>
Contributed to accounting modules, storefronts, and REST APIs using PHP, React, and MySQL.

## Hackathon awards

| Placement | Event | Field |
| --- | --- | --- |
| **2nd place** | Promptify · Jai Hind College | 35+ participants |
| **3rd place** | Birla College Hackathon | 50+ teams |

## Project index

<p>
  <a href="./assets/profile-project-wall.jpg"><img src="./assets/profile-project-wall.jpg" width="280" alt="Illustrated project wall with sketches for document filing, inventory, learning, commerce, and other projects"></a>
</p>

| Domain | Projects |
| --- | --- |
| **SaaS and business operations** | [Steel correspondence workspace](#steel-project-correspondence-workspace) · Email review and project filing. **Catering platform** · Quotations and kitchen operations. **Financial CRM** · Leads, client families, investments, insurance, and reporting. **Messaging SaaS** · Concurrent messaging instances, scheduling, and automated deployment. |
| **ERP, accounting, and booking** | **Construction ERP** · Stock reconciliation, material dispatch, and reporting. **Accounting platform** · Business accounting workflows. **Studio booking system** · Equipment reservations. |
| **Education** | **Learning management platform** · Course checkout, assessments, and live classes. **Academy portal** · Attendance, leave, and enquiries. **Dance studio system** · Admissions, batches, and fees. **High school website** · Public school site. |
| **Commerce and websites** | **Confectionery storefront** · Custom box builder, payment webhooks, and weight-based courier shipping. **Pharmacy storefront** · Pharmacist-assisted prescription-to-cart, checkout, and inventory batch tracking. **Herbal products storefront** · E-commerce. **Product catalogue** · Browsable catalogue. **Portfolio website** · Public portfolio. |

## Technical skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,tailwind,nodejs,nestjs,php,go,prisma,mysql,postgres,redis,docker,githubactions,aws&amp;perline=8&amp;theme=dark" alt="TypeScript, JavaScript, React, Next.js, Tailwind CSS, Node.js, NestJS, PHP, Go, Prisma, MySQL, PostgreSQL, Redis, Docker, GitHub Actions, and AWS">
</p>

**Frontend** · React, Next.js, Tailwind CSS, shadcn/ui<br>
**APIs and data** · Node.js, Express, NestJS, PHP, Go, Prisma, MySQL, PostgreSQL, Redis<br>
**Deployment** · Docker, GitHub Actions, AWS Lightsail, Linux, Nginx

## GitHub activity

<p>
  <a href="https://github.com/mohit131415?achievement=pull-shark&amp;tab=achievements"><img src="https://img.shields.io/badge/Pull_Shark-x2-0969DA?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub Pull Shark level 2"></a>
  <a href="https://github.com/mohit131415?achievement=quickdraw&amp;tab=achievements"><img src="https://img.shields.io/badge/Achievement-Quickdraw-8250DF?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub Quickdraw achievement"></a>
  <a href="https://github.com/mohit131415?achievement=yolo&amp;tab=achievements"><img src="https://img.shields.io/badge/Achievement-YOLO-1A7F37?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub YOLO achievement"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mohit131415/mohit131415/output/github-contribution-grid-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/mohit131415/mohit131415/output/github-contribution-grid-snake.svg" alt="Animated snake moving across my GitHub contribution grid" width="850">
  </picture>
</p>

<p align="center">
  <img src="./github-metrics.svg" width="480" alt="GitHub metrics with repository activity, most-used languages, and contribution calendar">
</p>

<details>
  <summary>Activity graph snapshot</summary>
  <img src="./activity-graph.svg" width="850" alt="Saved snapshot of my contribution activity graph">
</details>

## Education

**B.Sc. Information Technology** · K.C. College, HSNC University, Mumbai · 2023–2026 · 8.21/10 CGPA

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0B1B29,100:247E83&amp;height=70&amp;section=footer" width="100%" alt="">
