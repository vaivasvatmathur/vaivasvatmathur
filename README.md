<a href="https://my-1min-intro-website.vercel.app"><img src="./assets/hero.svg" width="100%" alt="Vaivasvat Mathur. Full-stack developer building software you can rely on." /></a>

<a href="https://my-1min-intro-website.vercel.app"><img src="./assets/link-intro.svg" width="160" alt="1-minute intro" /></a>
<a href="https://www.linkedin.com/in/vaivasvat-mathur24"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/link-linkedin-dark.svg" /><img src="./assets/link-linkedin-light.svg" width="160" alt="LinkedIn" /></picture></a>
<a href="https://leetcode.com/u/vaivasvat_mathur/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/link-leetcode-dark.svg" /><img src="./assets/link-leetcode-light.svg" width="160" alt="LeetCode" /></picture></a>
<a href="mailto:mathurvaivasvat@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/link-email-dark.svg" /><img src="./assets/link-email-light.svg" width="160" alt="Email" /></picture></a>

I'm a third-year Information Technology student at Amity University. I build full-stack web apps and REST APIs, and the part that interests me most is what a system does when one piece of it stops working. In summer 2026 I was a product engineering intern at Cedur.

## Projects

<a href="https://github.com/vaivasvatmathur/FailFence"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/failfence-dark.svg" /><img src="./assets/failfence-light.svg" width="100%" alt="FailFence. The login service just went down. Who gets in? An app that fails open answers a forged token with 200 and leaks protected data. An app that fails closed answers 401." /></picture></a>

**[FailFence](https://github.com/vaivasvatmathur/FailFence)** runs your app in Docker, cuts it off from its login, policy or Redis service, and checks whether protected data leaks. It found all 18 weaknesses I planted in the sample app, with no false alarms on the 16 safe setups. I also ran it against Kong, APISIX and Authorizer.

Built with Python, FastAPI, Docker, React and TypeScript. Read [how it works](https://github.com/vaivasvatmathur/FailFence/blob/main/docs/how-it-works.md) or the [test results on real products](https://github.com/vaivasvatmathur/FailFence/tree/main/evaluation).

<details>
<summary>See the dashboard</summary>
<br />
<img src="https://raw.githubusercontent.com/vaivasvatmathur/FailFence/main/docs/images/finding.png" width="100%" alt="A FailFence finding: a forged token gets HTTP 200 while the auth service is failing, and HTTP 401 afterwards" />
<img src="https://raw.githubusercontent.com/vaivasvatmathur/FailFence/main/docs/images/map.png" width="100%" alt="FailFence service map showing which services each request touches" />
</details>

<br />

<a href="https://github.com/vaivasvatmathur/Cedur-Free-Tool"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cedur-dark.svg" /><img src="./assets/cedur-light.svg" width="100%" alt="Cedur. Finds the payslip line that is wrong before you file it. In this sample, state insurance is 98 on the payslip and should be 113." /></picture></a>

**[Cedur Payroll Compliance Checker](https://github.com/vaivasvatmathur/Cedur-Free-Tool)** checks a payroll file against Indian rules for EPF, EPS, ESI, Professional Tax, HRA and tax regime. You get findings per employee and a PDF report. I built it during my internship at Cedur.

Built with Next.js, TypeScript and Supabase. [Try the live demo](https://cedur-free-tool-rhl5.vercel.app).

<br />

<a href="https://github.com/vaivasvatmathur/AmiSphere-Alumni-Portal"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/amisphere-dark.svg" /><img src="./assets/amisphere-light.svg" width="100%" alt="AmiSphere. Alumni records that stay current, because alumni update them. In this sample, a graduate replaces an old role and city with new ones." /></picture></a>

**[AmiSphere Alumni Portal](https://github.com/vaivasvatmathur/AmiSphere-Alumni-Portal)** is one shared home for alumni records that usually end up scattered across spreadsheets. Admins search, filter and bulk-import records, and graduates keep their own career details up to date through a separate login.

Built with React, Node.js, Express, Prisma and PostgreSQL. [Try the live demo](https://amishpere.netlify.app).

## What I work with

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg" /><img src="./assets/stack-light.svg" width="100%" alt="Languages: Java, Python, TypeScript, JavaScript, C++. Frontend: React, Next.js, Tailwind CSS, Vite. Backend: Node.js, Express, FastAPI, Spring Boot. Data: PostgreSQL, MongoDB, Supabase, Prisma, SQLite. Tooling: Docker, Git, GitHub Actions, Vercel." /></picture>

<br />
<br />

<a href="https://my-1min-intro-website.vercel.app"><img src="./assets/minute.svg" width="100%" alt="Got one minute? Meet me properly on my intro site." /></a>

The intro site is built with React and Vite, and [its code is here](https://github.com/vaivasvatmathur/my_1min-intro_website).
