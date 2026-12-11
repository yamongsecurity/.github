<div align="center">

<img src="https://raw.githubusercontent.com/yamongsecurity/.github/main/profile/assets/banner.png" alt="Yamong Security" width="100%" />

# Yamong Security

**Least-privilege access and data protection for enterprise AI agents**

[Website](https://yamong.io) · [한국어](https://yamong.io/ko) · [Blog](https://yamong.io/blog) · [LinkedIn](https://www.linkedin.com/company/yamong-security/) · [Request a demo](https://yamong.io/contact)

</div>

---

## 👋 About us

Employees no longer just use software handed to them. They build and run their own AI agents with coding agents and vibe coding. Those agents read files, run commands, and call external systems with the employee's permissions.

**Yamong Security** maps every AI tool and agent in use, shows what data each one can reach, and enforces least-privilege guardrails, so security doesn't slow down AI adoption.

<p align="center">
  <img src="https://raw.githubusercontent.com/yamongsecurity/.github/main/profile/assets/hero.webp" alt="Yamong view of AI agents used by engineering, finance, support and sales teams" width="90%" />
</p>

> Governed AI is AI your teams can trust with real work.

## 🧩 What you can do with Yamong

Five modular products cover the path from discovery to data protection. Each one stands on its own, so you can start with the one you need most.

### 01 · AI Discovery: find every AI in your company

- Collect execution traces from endpoints and servers, plus asset data from cloud management APIs
- Detect coding agents, internal agents, MCP servers, and custom bots, including unapproved shadow AI
- Review evidence such as version, OS user, and observed path for each asset
- Record an owner and policy status for every confirmed asset in one inventory

<p align="center"><img src="https://raw.githubusercontent.com/yamongsecurity/.github/main/profile/assets/ai-discovery.png" alt="AI Discovery console" width="85%" /></p>

### 02 · AI Identity: give each agent an identity and a permission ceiling

- Connect your enterprise IdP to confirm each agent's owner and business responsibility
- Get a proposed role (tools and paths) based on what the agent is meant to do
- Register only what fits within the employee's maximum permissions and organization prohibitions
- Tune the baseline from real usage history, with every change recorded

<p align="center"><img src="https://raw.githubusercontent.com/yamongsecurity/.github/main/profile/assets/ai-identity.png" alt="AI Identity console" width="85%" /></p>

### 03 · AI-SPM: uncover over-privileged agents and risky data paths

- Gather agents, roles, external identities (such as AWS IAM and GitHub), and connected resources
- See how an agent connects through its role and identity to business assets in one relationship graph
- Inspect the IAM roles, policies, and bindings behind each path
- Prioritize which paths to review by combining asset sensitivity with permission evidence

<p align="center"><img src="https://raw.githubusercontent.com/yamongsecurity/.github/main/profile/assets/ai-spm.png" alt="AI-SPM relationship graph" width="60%" /></p>

### 04 · Security Gateway: block out-of-scope actions before they execute

- Limit each request to the tools registered for the agent
- Define the tools, files, and paths that a specific request actually needs
- Compare the tool calls the LLM returns against that scope, and hold anything outside it
- Explain why a call was held, recheck the revision, and forward it once it fits

<p align="center"><img src="https://raw.githubusercontent.com/yamongsecurity/.github/main/profile/assets/security-gateway.png" alt="Security Gateway revising an out-of-scope call" width="85%" /></p>

### 05 · AI DLP: protect sensitive data sent to external AI with SYMMETRA

- Employees type as usual in commercial AI tools, without stripping names or figures
- The gateway detects sensitive spans such as company names, people, and amounts
- Each span is swapped for a realistic substitute that fits the sentence, instead of a context-breaking `[MASK]`
- The external AI only sees substitutes; originals are restored inside your network

## 🔍 What makes Yamong different

**What AI says and what AI actually does are different things.**

- **Runtime visibility.** Link every prompt to the shell, file, and network actions it triggers (Linux BPF, macOS SysExt, Windows WFP), and catch file reads and outbound calls hidden behind chat output.
- **Task-level guardrails on top of your IAM.** Keep your existing permissions and add one more layer: what the agent may do for *this specific request*, including actions triggered by indirect prompt injection.
- **Local LLMs and custom agents.** Endpoint OS connection control linked with the gateway covers what API proxies miss.

## 🛡️ Built for enterprise

- 💻 **Windows, macOS, and Linux:** Windows 11 Enterprise, macOS 15+, Ubuntu 24.04, Debian 12
- 🏢 **Your prompts stay in your environment:** run the gateway on-premises or in your VPC; raw prompts are never collected
- ↩️ **Zero lock-in, instant rollback:** switch any rule to audit mode, or uninstall to restore your environment

## 🏆 Team

Co-founders **Changhyun Lee** (CEO) and **Yejun Ko** were both named among **South Korea's Top 10 Cybersecurity Talents (2025)**.

---

## 🇰🇷 한국어 소개

**야몽 시큐리티(Yamong Security)** 는 기업과 기관을 위한 AI 접근 권한 관리와 정보 보호 솔루션을 만듭니다.

사용 중인 AI 현황과 접근 범위를 확인하고, 업무에 필요한 권한과 보호 정책을 적용합니다. 미승인 외부 AI 접속 차단부터 사내 데이터 접근 통제까지 단계별로 도입할 수 있습니다.

| 단계 | 제품 | 할 수 있는 일 |
|------|------|------|
| 발견 | AI Discovery | 직원 PC, 서버, 클라우드에서 Coding Agent, 사내 Agent, MCP 서버, 미승인 AI까지 찾아 하나의 목록으로 관리 |
| 권한 | AI Identity | 기업 IdP와 연동해 Agent별 소유자를 정하고, 직원 권한 상한 안에서 필요한 권한만 부여 |
| 점검 | AI-SPM | Agent에서 역할, 신원, 업무 자산으로 이어지는 경로를 그래프로 보고 불필요한 권한과 위험 경로 점검 |
| 통제 | Security Gateway | 요청마다 필요한 도구와 파일 범위를 정하고, 범위를 벗어난 행동만 실행 전에 보류 |
| 보호 | AI DLP | SYMMETRA가 민감정보를 문맥에 맞는 대체어로 바꿔 외부 AI에 보내고 사내에서 원문으로 복원 |

> 야몽은 보안 때문에 AI 도입을 늦추지 않게 합니다.

👉 [yamong.io/ko](https://yamong.io/ko)

---

<div align="center">

📫 [contact@yamong.io](mailto:contact@yamong.io) · 5F, 151 Teheran-ro, Gangnam-gu, Seoul, South Korea

</div>
