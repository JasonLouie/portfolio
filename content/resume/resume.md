<!--
Welcome to resume.lol!

This is the template you can use to get started.

Full credit for this template goes to Jake. Original template is in LaTeX here:

https://www.overleaf.com/latex/templates/jakes-resume/syzfjbzwjncs

------

Easily remove personal info by using a variable follow with a second value and "||":

@NAME=Real Name||Hidden Name

and change @REDACTED to be true

@REDACTED=true
-->
@REDACTED=false
@NAME=Jason Louie
@EMAIL=jason.louie.614@gmail.com
@PHONE=(917) 847-2469
@LINKEDIN=JasonLouie614||REDACTED
@GITHUB=JasonLouie||REDACTED
@LOCATION= New York, NY
@CITIZEN=U.S. Citizen

# {NAME}

<div class="section headerInfo">

- {LOCATION}
- {CITIZEN}
- {PHONE}
- [{EMAIL}](mailto:{EMAIL})
- [linkedin.com/in/{LINKEDIN}](https://linkedin.com/in/{LINKEDIN})
- [github.com/{GITHUB}](https://github.com/{GITHUB})
- [jlouie-portfolio.vercel.app](https://jlouie-portfolio.vercel.app/)

</div>

## Professional Summary
Full-stack software engineer and Georgia Tech M.S. CS student (4.0 GPA) who builds and tests web and mobile apps end-to-end with React, React Native, Next.js, TypeScript, and Node.js. Built fully functional v1s of four startup products with Claude API features and **1,700+ automated tests**, and now reviews code and tests a pre-launch health-records platform, logging **550+ defects**.

## Education
### **Georgia Institute of Technology**&nbsp;|&nbsp;*Master of Science in Computer Science*&nbsp;| Atlanta, GA <span class="spacer"></span><span class="normal">Jan. 2026 &ndash; Expected Dec. 2028</span>
- **GPA: 4.0** | Coursework: Introduction to Information Security, Software Analysis

### **Per Scholas**&nbsp;|&nbsp;*Certificate in Software Engineering*&nbsp;| Remote <span class="spacer"></span><span class="normal">Aug. 2025 &ndash; Nov. 2025</span>

### **CUNY Hunter College**&nbsp;|&nbsp;*Bachelor of Arts in Computer Science*&nbsp;| New York, NY <span class="spacer"></span><span class="normal">Aug. 2019 &ndash; Jan. 2023</span>
- Minor in Mathematics | GPA: 3.7

## Experience

### **Product Development &amp; QA Intern**&nbsp;| OraFile Inc. | New York, NY <span class="spacer"></span><span class="normal"> Aug. 2026 &ndash; Present </span>
- Test a pre-launch health-records platform on web and iOS across patient, provider, and admin roles, logging **550+ defects** (**98 high-severity**) and verifying **100+ fixes**
- Reviewed Node.js and React Native code, tracing **200+ open defects** to source and filing **25 findings** (**9 high-severity**)
- Diagnosed slow fix cycles as logic duplicated across clients with no automated tests, and proposed a refactor plan with a shared core package and a CI gate
- Developed a Node.js QA harness on the Chrome DevTools Protocol that automates WCAG contrast, session, and audit-log checks; proposed a smoke-test checklist and release-safety process

### **Software Engineering Intern**&nbsp;| GTechFin Inc. | Remote <span class="spacer"></span><span class="normal"> Apr. 2026 &ndash; Aug. 2026 </span>
- One of two engineers owning **four products** end-to-end (Next.js web and React Native mobile), building v1s in **4&ndash;6 weeks**
- **Promoted to lead** on two Expo and Supabase apps, adding Claude API features with rate limiting and row-level security
- Wrote **1,700+ automated tests** across Playwright E2E, Jest, and Vitest, and verified releases across browsers and devices
- Engineered Node.js/Express REST services on PostgreSQL with Docker, GitHub Actions CI/CD, Redis rate limiting, and LLM failover across Claude, OpenAI, and Groq

### **Freelance Web Developer**&nbsp;| Family Buddies | Remote <span class="spacer"></span><span class="normal"> Apr. 2026 &ndash; Jun. 2026 </span>
- Shipped a responsive production site for a New York elderly-care service with Next.js, TypeScript, and Tailwind CSS, scoring **100** on Lighthouse Performance and SEO
- Implemented a contact pipeline that saves submissions to Google Sheets, protected by Cloudflare Turnstile and a honeypot
- Designed accessible, mobile-first layouts with Framer Motion; deployed on Vercel and **retained for monthly maintenance**

### **AI Model Quality Analyst**&nbsp;| Data Annotation | Remote <span class="spacer"></span><span class="normal"> Apr. 2024 &ndash; Jul. 2024 </span>
- Evaluated **hundreds** of AI-generated Python, Java, and C++ submissions for correctness and efficiency using unit tests
- Ranked competing model responses against a multi-criteria rubric (correctness, efficiency, readability, security), writing feedback used to refine the model's code generation

## Technical Skills
<span class="indent"></span>**Languages**: Python, JavaScript (ES6+), TypeScript, C#, C++, Java, SQL, HTML5, CSS3

<span class="indent"></span>**Frameworks**: React, React Native, Expo, Next.js, Node.js, Express.js, REST APIs, Redux, Tailwind CSS, Drizzle, Zod, WebSockets

<span class="indent"></span>**AI / LLM**: Anthropic Claude API, OpenAI API, Groq, Claude Code, Prompt Engineering, LLM Evaluation

<span class="indent"></span>**Tools & Databases**: Git, GitHub Actions (CI/CD), Docker, Postman, Vercel, Render, Supabase, Redis, PostgreSQL, MongoDB

<span class="indent"></span>**Software Testing**: Unit, E2E, Regression, Accessibility (WCAG), Code Review, Jest, Vitest, Playwright, Pytest, JUnit


## Projects
### [PokéGuesser](https://pokeguesser-frontend.onrender.com/) <span class="tech-stack">&nbsp;| *React, Node.js, Express, MongoDB, Zustand, Passport.js, JWT, Fuse.js*</span><span class="spacer"></span><span class="normal">Nov. 2025 &ndash; Dec. 2025</span>
- Built a responsive React app with Zustand middleware that syncs game state across local storage and a cloud database
- Secured user sessions with a Node.js/Express API using Passport.js strategies and JWTs stored in cookies
- Delivered near-instant search on a **1,000+ item dataset** with memoized fuzzy search via Fuse.js

### [ChatForge](https://github.com/JasonLouie/ChatForge) <span class="tech-stack">&nbsp;| *Python, Tkinter, TCP/UDP Sockets, Multithreading*</span><span class="spacer"></span><span class="normal">Jun. 2022 &ndash; Aug. 2022</span>
- Created a Python desktop chat app with real-time text, voice, and video over TCP/UDP sockets and multithreading
- Achieved **20&ndash;80 ms latency** over metropolitan-area networks, with live network-quality monitoring
- Cut key-function execution time by **47%** after profiling with cProfile
