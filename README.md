<div align="center">

<img src="https://github.com/TejasSinha12/TejasSinha12/raw/main/dark.svg" alt="Tejas Sinha - terminal style profile card" width="100%"/>

<br/><br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=6E9FFF&center=true&vCenter=true&width=700&lines=Hi%2C+I'm+Tejas+Sinha;I+build+developer+tools+for+AI+coding+agents;Make+websites+fast%2C+and+prove+it;Catch+prompt+regressions+before+users+do)](https://github.com/TejasSinha12)

<br/>

[![Open to Work](https://img.shields.io/badge/Open%20to%20Work-%2300C853.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TejasSinha12)
&nbsp;
![Profile Views](https://komarev.com/ghpvc/?username=TejasSinha12&color=6E9FFF&style=for-the-badge&label=Profile+Views)

</div>

---

## 👨‍💻 About me

```yaml
name      : Tejas Sinha
education : AI & ML
building  : open-source tools that let AI coding agents (Claude Code, Cursor, Codex) prove their work
languages : TypeScript · Java · Python
also      : Minecraft server tooling: anti-cheat, plugins, an automatic PvP video editor
status    : open to work & collaborations
```

I like tools that show their evidence. Both projects below only report a win when a before-and-after
measurement proves it, and every result in their READMEs comes from a real run on a real open-source project.

---

## 🚀 Open-source projects

### ⚡ [vitalsfix](https://github.com/TejasSinha12/vitalsfix): make any website fast, and prove it

Your AI agent measures the page with Lighthouse, fixes what's slow one change at a time, and keeps a fix
only when the scores prove it helped. Detects 15 frameworks (Next.js, Nuxt, Astro, SvelteKit, Hugo, Jekyll…) and
shows only the fixes for yours.

| Real run | Result |
|---|---|
| 3D developer portfolio (Vite, React, three.js) | Score **77 → 95**, download **22.6 MB → 2.6 MB** |
| React Router starter | First paint **1.5 s → 0.76 s** |
| beautiful-jekyll | Layout shift **0.054 → 0.004**, first paint **1.8 s → 1.35 s** |

```bash
npx vitalsfix init                          # adds the skill to Claude Code / Cursor / Codex
npx vitalsfix audit http://localhost:3000   # or run it yourself
```

<img src="https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/Lighthouse-F44B21?style=flat-square&logo=lighthouse&logoColor=white"/> <a href="https://www.npmjs.com/package/vitalsfix"><img src="https://img.shields.io/npm/v/vitalsfix.svg?style=flat-square"/></a> <img src="https://github.com/TejasSinha12/vitalsfix/actions/workflows/ci.yml/badge.svg"/>

### 🧪 [regressly](https://github.com/TejasSinha12/regressly): regression tests for prompts and LLM apps

Change a prompt, switch models, or tweak the code that builds a prompt, and regressly tells you which answers
got worse before your users do. It tests the prompt and tools your app *really* sends, read straight from your
code (zod `tool()`, Python `@tool`, Pydantic models), and compares every run with a baseline.

```
Compared with .regressly/baseline.json
  Quality  100 -> 83  -17
    ✗ refund policy passed before, fails now
Quality dropped. Failing.
```

```bash
npx github:TejasSinha12/regressly init && npx github:TejasSinha12/regressly test   # free, no API key
```

<img src="https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/Claude%20%C2%B7%20OpenAI%20%C2%B7%20Ollama-6E9FFF?style=flat-square"/> <img src="https://github.com/TejasSinha12/regressly/actions/workflows/ci.yml/badge.svg"/>

---

## 🧩 More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧠 <a href="https://github.com/TejasSinha12/Astraeus">Astraeus</a></h4>
      Multi-agent AI framework: a team of agents plans, writes and reviews code changes, with a reasoning replay
      timeline you can scrub through. FastAPI + Next.js, Docker.
    </td>
    <td width="50%" valign="top">
      <h4>🔍 <a href="https://github.com/TejasSinha12/ByteSpectre">ByteSpectre</a></h4>
      Inspects Java JARs, Minecraft mods and plugins: ASM bytecode analysis, CFR decompiling, and a risk score
      for suspicious behaviour. Spring Boot + React.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔔 <a href="https://github.com/TejasSinha12/Real-Time-Notification-System">Real-Time Notification System</a></h4>
      Spring Boot backend with WebSocket delivery, an async queue, retries and rate limiting.
    </td>
    <td width="50%" valign="top">
      <h4>🎮 Minecraft server tooling <sub>(private)</sub></h4>
      Built for the DG Network Minecraft server: anti-cheat, Paper plugins and minigames, and DG Clips, which
      records PvP fights and edits them into YouTube Shorts automatically.
    </td>
  </tr>
</table>

---

## 🛠️ Tech stack

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-%236DB33F.svg?style=for-the-badge&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)

</div>

---

## 📊 GitHub activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=TejasSinha12&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D&card_width=500" alt="GitHub streak"/>
  <br/><br/>
  <img height="180em" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=TejasSinha12&theme=tokyonight" alt="Stats"/>
  &nbsp;
  <img height="180em" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=TejasSinha12&theme=tokyonight" alt="Most-used languages"/>
</div>

---

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TejasSinha12)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tejassinha12@gmail.com)

⭐ If vitalsfix or regressly saves you time, a star helps other people find them.

</div>
