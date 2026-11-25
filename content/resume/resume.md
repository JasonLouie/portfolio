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
Full-stack software engineer and Georgia Tech M.S. CS student (4.0 GPA) building web and mobile products with React, React Native, Next.js, TypeScript, Node.js, and Python. Experienced in LLM features, test automation, and code review.

## Education
### **Georgia Institute of Technology**&nbsp;|&nbsp;*Master of Science in Computer Science*&nbsp;| Atlanta, GA <span class="spacer"></span><span class="normal">Jan. 2026 &ndash; Expected Dec. 2028</span>
- **GPA: 4.0** | Coursework: Information Security, Software Analysis; in progress: Network Security, Computer Graphics

### **Per Scholas**&nbsp;|&nbsp;*Certificate in Software Engineering*&nbsp;| Remote <span class="spacer"></span><span class="normal">Aug. 2025 &ndash; Nov. 2025</span>

### **CUNY Hunter College**&nbsp;|&nbsp;*Bachelor of Arts in Computer Science*&nbsp;| New York, NY <span class="spacer"></span><span class="normal">Aug. 2019 &ndash; Jan. 2023</span>
- Minor in Mathematics | GPA: 3.7

## Experience

### **Software Engineering Intern**&nbsp;| Panthora | Remote <span class="spacer"></span><span class="normal"> Nov. 2026 &ndash; Present </span>
- Sole engineer on the AI consultancy's website: built and deployed it with Next.js on Cloudflare Workers and Supabase, with a rate-limited chat API that redacts personal data before storage, and **210+ tests**
- Built a Python (FastAPI, Pydantic) invoice-approval and document Q&A training capstone with one-time approval tokens, duplicate-safe posting, n8n workflows, and held-out evals

### **Product Development &amp; QA Intern**&nbsp;| OraFile Inc. | New York, NY <span class="spacer"></span><span class="normal"> Aug. 2026 &ndash; Present </span>
- Built a React Native redesign of the patient app, simplifying record entry and AI-assisted upload and meeting WCAG AA button contrast; concept approved by management and published for developer review
- Wrote **120+ code-level fix recommendations**; developers merged a PR for high-severity items, which I then tested
- Test two health-records products on web, iOS, and Android, logging **830+ defects** and verifying **530+ fixes** (**90 of 135 high-severity**)
- Built a Node.js test automation harness on the Chrome DevTools Protocol for accessibility, session, and audit-log checks

### **Software Engineering Intern**&nbsp;| GTechFin Inc. | Remote <span class="spacer"></span><span class="normal"> Apr. 2026 &ndash; Aug. 2026 </span>
- Built **four pre-launch products** (Next.js web, React Native mobile) on a small team, from architecture through deployment
- Took over as lead on two mobile apps, delivering one v1 within its **4&ndash;6 week** target, with Claude API features, OAuth, and row-level security
- Grew test suites to **1,400+ automated tests** with Playwright, Jest, and Vitest
- Built Node.js/Express services on PostgreSQL with Docker and GitHub Actions CI; on other apps, added Redis rate limiting and Claude-to-Groq fallback

### **Freelance Web Developer**&nbsp;| Family Buddies | Remote <span class="spacer"></span><span class="normal"> Apr. 2026 &ndash; Jun. 2026 </span>
- Shipped a responsive production site for a New York elderly-care service with Next.js, TypeScript, and Tailwind CSS, scoring **100** on Lighthouse Performance and SEO
- Added a spam-protected contact pipeline to Google Sheets; deployed on Vercel and **retained for monthly maintenance**

### **AI Model Quality Analyst**&nbsp;| Data Annotation | Remote <span class="spacer"></span><span class="normal"> Apr. 2024 &ndash; Jul. 2024 </span>
- Evaluated **hundreds** of AI-generated Python, Java, and C++ submissions for correctness and efficiency using unit tests
- Ranked competing model responses against a multi-criteria rubric (correctness, efficiency, readability, security), writing feedback used to refine the model's code generation

## Technical Skills
<span class="indent"></span>**Languages**: Python, JavaScript (ES6+), TypeScript, C#, C++, Java, SQL, HTML5, CSS3

<span class="indent"></span>**Frameworks**: React, React Native, Expo, Next.js, Node.js, Express.js, FastAPI, Pydantic, REST APIs, Tailwind CSS, Drizzle, Zod

<span class="indent"></span>**AI / LLM**: Anthropic Claude API, OpenAI API, Groq, Claude Code, Prompt Engineering, LLM Evaluation

<span class="indent"></span>**Tools & Databases**: Git, GitHub Actions (CI), Docker, Vercel, Cloudflare Workers, n8n, Supabase, Redis, PostgreSQL, MongoDB

<span class="indent"></span>**Software Testing**: Unit, E2E, Regression, Accessibility (WCAG), Code Review, Jest, Vitest, Playwright, Pytest, JUnit


## Projects
### [PokéGuesser](https://pokeguesser-frontend.onrender.com/) <span class="tech-stack">&nbsp;| *React, Node.js, Express, MongoDB, Zustand, Passport.js, JWT, Fuse.js*</span><span class="spacer"></span><span class="normal">Nov. 2025 &ndash; Dec. 2025</span>
- Built a responsive React app with Zustand middleware that syncs game state across local storage and a cloud database
- Secured user sessions with a Node.js/Express API using Passport.js strategies and JWTs stored in cookies
- Delivered near-instant search on a **1,000+ item dataset** with memoized fuzzy search via Fuse.js

### [ChatForge](https://github.com/JasonLouie/ChatForge) <span class="tech-stack">&nbsp;| *Python, Tkinter, TCP/UDP Sockets, Multithreading*</span><span class="spacer"></span><span class="normal">Jun. 2022 &ndash; Aug. 2022</span>
- Created a Python desktop chat app with real-time text, voice, and video over TCP/UDP sockets and multithreading
