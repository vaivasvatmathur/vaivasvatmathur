<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:020617,50:0F172A,100:0891B2&height=180&section=header&text=Vaivasvat%20Mathur&fontSize=46&fontColor=F8FAFC&fontAlignY=40&desc=Full-Stack%20%C2%B7%20Backend%20%C2%B7%20Systems%20That%20Fail%20Safely&descAlignY=66&descSize=16" width="100%" alt="Vaivasvat Mathur. Full-stack, backend, systems that fail safely." />

<a href="https://my-1min-intro-website.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3000&pause=1200&color=06B6D4&center=true&vCenter=true&width=640&height=40&lines=%24+building+full-stack+products+end+to+end;%24+breaking+services+on+purpose+to+see+what+leaks;%24+turning+messy+rules+into+testable+code" alt="Building full-stack products end to end, breaking services on purpose to see what leaks, turning messy rules into testable code" />
</a>

<br/>

<a href="https://my-1min-intro-website.vercel.app"><img src="https://img.shields.io/badge/1--min_intro-0891B2?style=for-the-badge&logo=vercel&logoColor=white" alt="One-minute intro website" /></a>
<a href="https://www.linkedin.com/in/vaivasvat-mathur24"><img src="https://img.shields.io/badge/LinkedIn-0F172A?style=for-the-badge" alt="LinkedIn" /></a>
<a href="https://leetcode.com/u/vaivasvat_mathur/"><img src="https://img.shields.io/badge/LeetCode-0F172A?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode" /></a>
<a href="mailto:mathurvaivasvat@gmail.com"><img src="https://img.shields.io/badge/Email-0F172A?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email" /></a>

</div>

## <img src="https://api.iconify.design/lucide/terminal.svg?color=%2306B6D4" width="22" height="22" align="absmiddle" alt="" /> whoami

```yaml
name:       Vaivasvat Mathur
studying:   B.Tech Information Technology, 3rd year @ Amity University, Noida
previously: Product Engineering Intern @ Cedur (May - Jul 2026)
builds:     full-stack web apps, REST APIs, developer tooling
exploring:  cloud computing, networking, how systems behave when parts of them fail
open_to:    collaborating on useful projects with other developers
```

## <img src="https://api.iconify.design/lucide/layers.svg?color=%2306B6D4" width="22" height="22" align="absmiddle" alt="" /> Featured projects

### [FailFence](https://github.com/vaivasvatmathur/FailFence)

**Finds apps that let everyone in when their login service goes down.** <a href="https://github.com/vaivasvatmathur/FailFence/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/vaivasvatmathur/FailFence/tests.yml?branch=main&style=flat-square&label=tests" align="absmiddle" alt="Test status" /></a>

FailFence starts your app in Docker, cuts it off from one security dependency (auth, policy service or Redis), replays the same requests, and checks whether protected data leaks.

<p align="center">
  <a href="https://raw.githubusercontent.com/vaivasvatmathur/FailFence/main/docs/images/map.png"><img src="https://raw.githubusercontent.com/vaivasvatmathur/FailFence/main/docs/images/map.png" width="49%" alt="FailFence service map: documents-api calls auth-service, policy-service and redis" /></a>
  <a href="https://raw.githubusercontent.com/vaivasvatmathur/FailFence/main/docs/images/finding.png"><img src="https://raw.githubusercontent.com/vaivasvatmathur/FailFence/main/docs/images/finding.png" width="49%" alt="FailFence finding: a forged token gets HTTP 200 while the auth service is failing and HTTP 401 afterwards" /></a>
</p>

- **Four fault types:** refused connections, timeouts, latency and packet loss, injected with `iptables` and `tc`
- **Proof, not guesses:** plants a random secret in the protected data, so a leak is confirmed by content instead of a status code
- **Measured:** found 18 of 18 weaknesses planted in the sample app, with 0 false alarms on 16 safe configurations
- **Run on real software:** tested against Kong, APISIX and Authorizer, with predictions committed before the first measured run

`Python` `FastAPI` `Docker` `SQLite` `React` `TypeScript` `Tailwind CSS` `GitHub Actions`

[**View code →**](https://github.com/vaivasvatmathur/FailFence) &nbsp;·&nbsp; [How it works](https://github.com/vaivasvatmathur/FailFence/blob/main/docs/how-it-works.md) &nbsp;·&nbsp; [Evaluation](https://github.com/vaivasvatmathur/FailFence/tree/main/evaluation)

<table>
<tr>
<td width="50%" valign="top">

### [Cedur Payroll Compliance Checker](https://github.com/vaivasvatmathur/Cedur-Free-Tool)

**Audits Indian payroll before it gets filed.**

Upload a CSV or XLSX and get employee-level findings, expected vs actual values, a payroll health score and a PDF report. Built during my internship at Cedur.

- Rule-based checks for EPF, EPS, ESI, Professional Tax, HRA and tax regime
- State-wise Professional Tax slabs

`Next.js` `TypeScript` `Supabase` `Tailwind CSS`

[**View code →**](https://github.com/vaivasvatmathur/Cedur-Free-Tool) &nbsp;·&nbsp; [Live demo](https://cedur-free-tool-rhl5.vercel.app)

</td>
<td width="50%" valign="top">

### [AmiSphere Alumni Portal](https://github.com/vaivasvatmathur/AmiSphere-Alumni-Portal)

**One place for alumni records, kept current by the alumni.**

Admins manage, search and bulk-import records. Graduates update their own academic and career details, so the data doesn't go stale in a spreadsheet.

- JWT auth with separate admin and alumni roles
- Bulk CSV and XLSX import, search and filtering

`React` `Node.js` `Express` `Prisma` `PostgreSQL`

[**View code →**](https://github.com/vaivasvatmathur/AmiSphere-Alumni-Portal) &nbsp;·&nbsp; [Live demo](https://amishpere.netlify.app)

</td>
</tr>
</table>

> **Got a minute?** My [1-minute intro site](https://my-1min-intro-website.vercel.app) is the short, more personal version of this page. Built with React and Vite. [Source](https://github.com/vaivasvatmathur/my_1min-intro_website)

## <img src="https://api.iconify.design/lucide/cpu.svg?color=%2306B6D4" width="22" height="22" align="absmiddle" alt="" /> Tech stack

<table>
<tr><td><b>Languages</b></td><td><img src="https://skillicons.dev/icons?i=java,python,ts,js,cpp" height="40" alt="Java, Python, TypeScript, JavaScript, C++" /></td></tr>
<tr><td><b>Frontend</b></td><td><img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vite,html,css" height="40" alt="React, Next.js, Tailwind CSS, Vite, HTML, CSS" /></td></tr>
<tr><td><b>Backend</b></td><td><img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,spring" height="40" alt="Node.js, Express, FastAPI, Spring Boot" /></td></tr>
<tr><td><b>Data</b></td><td><img src="https://skillicons.dev/icons?i=postgres,mongodb,supabase,prisma,sqlite" height="40" alt="PostgreSQL, MongoDB, Supabase, Prisma, SQLite" /></td></tr>
<tr><td><b>Tooling</b></td><td><img src="https://skillicons.dev/icons?i=docker,git,github,githubactions,vercel,netlify" height="40" alt="Docker, Git, GitHub, GitHub Actions, Vercel, Netlify" /></td></tr>
</table>

## <img src="https://api.iconify.design/lucide/activity.svg?color=%2306B6D4" width="22" height="22" align="absmiddle" alt="" /> Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vaivasvatmathur&theme=github_dark" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vaivasvatmathur&theme=default" width="98%" alt="GitHub contribution summary" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=vaivasvatmathur&theme=github_dark" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=vaivasvatmathur&theme=default" width="48%" alt="Languages across public repositories" />
</picture>
<a href="https://leetcode.com/u/vaivasvat_mathur/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://leetcard.jacoblin.cool/vaivasvat_mathur?theme=dark&font=JetBrains%20Mono&ext=heatmap" />
    <img src="https://leetcard.jacoblin.cool/vaivasvat_mathur?theme=light&font=JetBrains%20Mono&ext=heatmap" width="48%" alt="LeetCode statistics and submission heatmap" />
  </picture>
</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vaivasvatmathur/vaivasvatmathur/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/vaivasvatmathur/vaivasvatmathur/output/github-contribution-grid-snake.svg" width="98%" alt="Snake moving across the GitHub contribution graph" />
</picture>

</div>

<div align="center">

**Have an idea worth building?** [Email me](mailto:mathurvaivasvat@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/vaivasvat-mathur24).

</div>
