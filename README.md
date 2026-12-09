<p align="center">
  <img width="100%" alt="Sanjana M" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:111827,55:312E81,100:0F766E&amp;height=190&amp;section=header&amp;text=Sanjana%20M&amp;fontSize=57&amp;fontColor=FFFFFF&amp;fontAlignY=41">
</p>

<h3 align="center">Software Engineer · Distributed Systems, Platform Engineering &amp; AI Infrastructure</h3>

<p align="center">
  <img height="28" src="https://img.shields.io/badge/Open_to_Work-15803D?style=for-the-badge" alt="Open to Work">
  <img height="28" src="https://img.shields.io/badge/Open_to_Relocation-4338CA?style=for-the-badge" alt="Open to Relocation">
</p>

<p align="center">
  <a href="https://github.com/SanjanaMShetty"><img height="36" src="https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/sanjana-m-shetty"><img height="36" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:sanjana2003sanju@gmail.com"><img height="36" src="https://img.shields.io/badge/Email-C5221F?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <a href="#about-me">About</a> · <a href="#how-i-engineer">How I Engineer</a> · <a href="#tech-stack">Stack</a> · <a href="#featured-projects">Projects</a> · <a href="#experience">Experience</a> · <a href="#education">Education</a>
</p>

---

<a name="about-me"></a>

## 👋 <img height="32" src="https://img.shields.io/badge/About_me-3730A3?style=for-the-badge" alt="About me">

At Dell PowerScale, I investigated filesystem concurrency, caching, and failures that surfaced under load. That work shapes what I build today in Go and Python, from gateways that share quota state across replicas to Kubernetes operators that manage GPU-backed inference.

**Core interests**

- Distributed storage, filesystem concurrency, and caching
- API reliability, shared quotas, and tenant isolation
- Asynchronous delivery, transactional outboxes, and retry policies
- Kubernetes operators, autoscaling, and rollout recovery
- GPU-backed LLM serving, inference routing, and latency measurement

---

<a name="how-i-engineer"></a>

## 🧭 <img height="32" src="https://img.shields.io/badge/How_I_Engineer-3730A3?style=for-the-badge" alt="How I Engineer">

| 🧯 Define failure behavior | 🔁 Build in recovery | 📈 Measure under load |
| --- | --- | --- |
| The rate limiter supports configurable Redis outage policies. Local fallback keeps requests moving, while fail-closed preserves strict quota enforcement. | The webhook engine records delivery work in PostgreSQL before queuing it. Operators can inspect failed attempts and replay deliveries. | I document benchmark conditions and test rollout recovery alongside request performance. |

---

<a name="tech-stack"></a>

## 🛠️ <img height="32" src="https://img.shields.io/badge/Tech_Stack-0F766E?style=for-the-badge" alt="Tech Stack">

<p align="center">
  <strong>Languages</strong><br>
  <img src="https://skillicons.dev/icons?i=cpp,c,go,py" alt="C++, C, Go, Python">
  <br><sub>C++, C, Go, Python</sub>
</p>

<p align="center">
  <strong>Backend &amp; Data</strong><br>
  <img src="https://skillicons.dev/icons?i=fastapi,postgres,redis" alt="FastAPI, PostgreSQL, Redis">
  <br><sub>FastAPI, PostgreSQL, Redis</sub>
</p>

<p align="center">
  <strong>Cloud &amp; Infrastructure</strong><br>
  <img src="https://skillicons.dev/icons?i=aws,kubernetes,docker,terraform,githubactions,linux" alt="AWS EKS, Kubernetes, Docker, Terraform, GitHub Actions, Linux">
  <br><sub>AWS EKS, Kubernetes, Docker, Terraform, GitHub Actions, Linux</sub>
</p>

<p align="center">
  <strong>Observability</strong><br>
  <img src="https://skillicons.dev/icons?i=prometheus,grafana" alt="Prometheus, Grafana">
  <br><sub>Prometheus, Grafana, OpenTelemetry</sub>
</p>

<p align="center">
  <strong>LLM Serving</strong><br>
  <img src="https://img.shields.io/badge/vLLM-374151?style=for-the-badge" alt="vLLM">
  <img src="https://img.shields.io/badge/NVIDIA_DRA-426500?style=for-the-badge" alt="NVIDIA DRA">
  <img src="https://img.shields.io/badge/KEDA-2563EB?style=for-the-badge" alt="KEDA">
</p>

### 📊 <img height="25" src="https://img.shields.io/badge/Proficiency_breakdown-475569?style=for-the-badge" alt="Proficiency breakdown">

| Experience | Skills |
| --- | --- |
| **Used professionally at Dell** | C++, C, Python, FreeBSD, Linux FUSE, file systems, concurrency debugging |
| **Built and tested in portfolio projects** | Go, FastAPI, REST APIs, PostgreSQL, Redis, Docker, Kubernetes, Helm, Prometheus, Grafana, OpenTelemetry |
| **Hands-on with model serving** | AWS EKS, Terraform, Kubernetes operators, KEDA, vLLM, NVIDIA DRA, llm-d |

---

<a name="featured-projects"></a>

## 🚀 <img height="32" src="https://img.shields.io/badge/Featured_projects-0F766E?style=for-the-badge" alt="Featured projects">

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SanjanaMShetty/llm-inference-platfrom">LLM Inference Platform</a></h3>
      <p><sub>Go · Kubernetes · vLLM · AWS EKS</sub></p>
      <ul>
        <li>Built a Go operator and a multi-tenant streaming gateway.</li>
        <li>Scaled inference with KEDA using queue, cache, and latency signals.</li>
        <li>Served Qwen on NVIDIA GPUs in EKS and tested rollout recovery.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SanjanaMShetty/distributed-rate-limiter">Distributed Rate Limiter</a></h3>
      <p><sub>Go · Redis · Lua · Prometheus</sub></p>
      <ul>
        <li>Shared quota state across gateway replicas with atomic Redis Lua scripts.</li>
        <li>Added configurable fail-open, fail-closed, and local fallback policies.</li>
        <li>Measured <strong>1,000 requests/s at 1.357 ms p99</strong> in a 30-second local Docker Compose run.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SanjanaMShetty/webhook-delivery-engine">Webhook Delivery Engine</a></h3>
      <p><sub>Python · FastAPI · PostgreSQL · Redis</sub></p>
      <ul>
        <li>Persisted delivery work with a transactional outbox.</li>
        <li>Sent signed webhooks asynchronously through Redis-backed workers.</li>
        <li>Added bounded retries, dead-letter handling, and manual replay.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/SanjanaMShetty/kumo-shindan">KumoShindan</a></h3>
      <p><sub>Python · LangGraph · Kubernetes</sub></p>
      <ul>
        <li>Investigated incidents with read-only access to pod status, events, and logs.</li>
        <li>Returned diagnoses with supporting Kubernetes evidence.</li>
        <li>Evaluated across <strong>10 fault scenarios</strong>.</li>
      </ul>
    </td>
  </tr>
</table>

---

<a name="experience"></a>

## 💼 <img height="32" src="https://img.shields.io/badge/Experience-3730A3?style=for-the-badge" alt="Experience">

### Software Engineer · Dell Technologies
*Bengaluru, India · July 2025 – August 2026*

- Resolved 25+ defects on Dell PowerScale, including cache prefetch timeouts, concurrency issues, and test harness deadlocks.
- Traced filesystem writer starvation to redundant speculative prefetching by concurrent readers with overlapping read-ahead ranges.
- Enabled FreeBSD inode-extension tests on Linux FUSE and adapted journal stress workloads to virtual cluster capacity.

### Software Engineering Intern · Dell R&D
*Bengaluru, India · May 2024 – July 2024*

- Built a Python and Django tool for lab server onboarding and configuration, and validated REST API workflows with Postman.

---

<a name="education"></a>

## 🎓 <img height="32" src="https://img.shields.io/badge/Education-3730A3?style=for-the-badge" alt="Education">

**Bachelor of Engineering in Computer Science & Engineering**  
GSSSIETW · Mysuru, India · December 2021 – August 2025  
CGPA **9.375**

<p align="right"><a href="#about-me">Back to top ↑</a></p>
