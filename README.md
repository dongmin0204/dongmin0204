<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0d1117,50:161b22,100:58A6FF&height=200&section=header&text=Dongmin%20Baek&fontSize=48&fontColor=58A6FF&fontAlignY=35&animation=fadeIn" width="100%" />

[![Notion](https://img.shields.io/badge/Notion-eeeeee?style=flat-square&logo=notion&logoColor=000000)](https://possible-ceder-94b.notion.site/eef04aa991434113b712551d4134061a)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/%EB%8F%99%EB%AF%BC-%EB%B0%B1-2b0345254/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:)
[![Solved.ac](https://img.shields.io/badge/solved.ac-17CE3A?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyTDMgN2w5IDE1IDktMTV6Ii8+PC9zdmc+&logoColor=white)](https://solved.ac/nm2205)
</div>

<p align="center"><b>Infrastructure engineer who re-verifies a fix after it ships.</b><br/><sub>GPU server room · on-prem IDC · CI/CD · upstream contributions</sub></p>

---

###  Tech Stack

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=000)
![NFS](https://img.shields.io/badge/NFS%20%2B%20Kerberos-555555?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)

---

###  Case Studies

| Case | What I did | Result |
|:---|:---|:---|
| **NFS session slot stall**<br/><sub>GPU server room · 10 GPU nodes, 268TB NFS home</sub> | Traced a 6-day home-directory hang with `mountstats`, NFS tracepoints and kernel source down to an old NAS kernel that never reclaims a stuck slot; ruled out the idmap theory with a kprobe measurement | Kernel rebuild (3.10 → 6.12)<br/>slot wait peak **587 → 12** |
| **updatedb disk saturation**<br/><sub>same NAS</sub> | Looked at 10-minute peaks instead of the daily average, found `updatedb` scanning 140M home files; after it came back with an OS rebuild, started keeping server config in Git + Ansible | %util ≥ 95% intervals<br/>**63–65/day → 3** |
| **Production DB backup & restore test**<br/><sub>on-prem IDC · PostgreSQL</sub> | Replaced replication + manual dumps with pgBackRest (WAL archiving) on the standby, kept copies on standby and NAS, restored into a separate DB to verify | Data loss window **≤ 5 min**<br/>NAS-only restore passed, monthly auto restore test |
| **CI/CD**<br/><sub>GitLab CE · 5 developers</sub> | Asked to "optimize tests", measured 952 pipelines first; cancelled duplicates, serialized deploys with `resource_group`, added standby runner and automatic rollback | Duplicate runs **41% → 1.1%**<br/>Deploy overlaps **0 / 199** |

---

###  Experience
 
| Period | Organization | Role |
|:---|:---|:---|
| 2026.08 ~ | ANT (DnK solutions) | FDE / DevOps Intern |
| 2026.01 ~ | [Dongguk iSN LAB](https://sites.google.com/dgu.ac.kr/dongguk-univ-isn-lab/dgu-isn-lab?authuser=0) | Research Intern — FaaS Autoscaling |
| 2026.01 ~ 2026.08 | [Dongguk Software Education Institute](https://sw.dongguk.edu/mainPage.do) | GPU Server Admin Intern |
| 2025 | [GDGoC Dongguk](https://github.com/GDSC-DGU) | Web/App Core Member |
| 2024.07 ~ 2025.02 | AiCPS LAB | Research Intern |
| 2024 ~ 2025 | [Farm System](https://github.com/DguFarmSystem/FarmSystem-FE) | Security & Web (Gen 3) → Frontend Lead (Gen 4) |
 
---

###  Open Source Contributions

| Project | Contribution | Status |
|:---|:---|:---|
| [gitlab-org/gitlab-runner](https://gitlab.com/gitlab-org/gitlab-runner) | [!8055](https://gitlab.com/gitlab-org/gitlab-runner/-/merge_requests/8055) Remove every leftover git lock file before fetching, so a stale `.git/logs/HEAD.lock` no longer makes auto gc fail on every job | Merged ([commit](https://github.com/gitlabhq/gitlab-runner/commit/bab4ca10bdafdee3c2e7910bf72eb2299b2d9a91)) |
| [gitlab-org/gitlab-runner](https://gitlab.com/gitlab-org/gitlab-runner) | [!7985](https://gitlab.com/gitlab-org/gitlab-runner/-/merge_requests/7985) Fix the 18.10 regression that logged `Could not create cache adapter` on every job when `[runners.cache]` has no `Type` | Approved |
| [llm-d/llm-d-router](https://github.com/llm-d/llm-d-router) | [#4543](https://github.com/llm-d/llm-d-router/pull/4543) Validate the static usage limit policy threshold in flow control | Merged |
| [llm-d/llm-d-router](https://github.com/llm-d/llm-d-router) | [#4595](https://github.com/llm-d/llm-d-router/pull/4595) Add attribute counts to the scheduler endpoint snapshot benchmark | Merged |
| [vllm-project/aibrix](https://github.com/vllm-project/aibrix) | [#3603](https://github.com/vllm-project/aibrix/pull/3603) Move gateway error-response builders into the `errresp` package | Merged |

<div align="center">

[![GitLab Contributor Stats](https://contributors.gitlab.com/users/dongmin0204/banner.svg)](https://contributors.gitlab.com/users/dongmin0204)

</div>

---

###  Featured Projects

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/CSID-DGU/admin_infra">
        <b>GPU Server Room Automation</b>
      </a>
      <br/>
      <sub>Dongguk GPU server room · 32 PRs</sub>
      <br/><br/>
      <sub>Account and container provisioning for GPU nodes<br/>Kerberos NFS home, GID management, expiry cleanup</sub>
      <br/><br/>
      <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white" />
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/2025-softbank-hackathon-final-navy/AI_Traffic_Controller">
        <b>AI Traffic Controller</b>
      </a>
      <br/>
      <sub>SoftBank Cloud Hackathon Finalist</sub>
      <br/><br/>
      <sub>Serverless prewarm controller based on DeepSeek EPLB<br/>Reduces cold starts with EMA forecasting and EPLB load balancing</sub>
      <br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
    </td>
  </tr>
</table>

---

###  Awards

| Year | Award | About |
|:---:|:---|:---|
| 2025 | 🥇 **SoftBank Cloud Hackathon** — Finalist ||
| 2025 | 🥇 **AIoT Creative Engineering Design Competition** — Grand Prize ||
| 2025 | 🥈 **Dongguk College of Advanced Convergence X-THON** — Excellence Award ||
| 2025 | 🥈 **Dongguk Open Source Development Contest** — 2nd Place ||
| 2024 | 🥇 **1st School of AI Convergence Software Hackathon** — Grand Prize ||

---

###  Stats

<div align="center">

<a href="https://solved.ac/nm2205">
  <img height="150" src="http://mazassumnida.wtf/api/v2/generate_badge?boj=nm2205" />
</a>

</div>

<div align="center">

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=dongmin0204&theme=github-compact&bg_color=0d1117&color=58A6FF&line=58A6FF&point=ffffff&area=true&hide_border=true)](https://github.com/dongmin0204)

</div>
<p align="center">
  <a href="https://gitfut.com/dongmin0204">
    <img
      src="https://gitfut.com/dongmin0204.png"
      alt="My GitFut card"
      width="220"
    >
  </a>
</p>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0d1117,50:161b22,100:58A6FF&height=120&section=footer&animation=fadeIn" width="100%" />

</div>
