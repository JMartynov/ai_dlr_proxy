Ниже — **реалистичный анализ**, где действительно можно построить **$100M+ AI security стартап**. Я опираюсь на рынок LLM security, funding и реальные продукты.

Коротко:
👉 рынок **очень ранний**, VC уже вложили десятки миллионов (например, Prompt Security привлекла **$5M seed и $18M Series A**) для защиты компаний от утечек данных и атак через генеративный AI. ([thesaasnews.com][1])

Но большинство продуктов **решают только одну проблему — prompt filtering**.

Из-за этого есть **две почти пустые ниши**, где реально построить большую компанию.

---

# Ниша №1 — AI DLP (Data Loss Prevention для LLM)

### Почему это огромный рынок

Сегодня происходит следующее:

```
Employee
↓
ChatGPT / Claude / Copilot
↓
вставляет:
- код
- customer data
- финансовые документы
```

Компании **не видят эти утечки**.

LLM security продукты обычно защищают **приложения**, но не **сотрудников**.

Некоторые стартапы вроде Prompt Security пытаются закрыть эту проблему, отслеживая использование AI-инструментов и анализируя prompts на утечки данных. ([finsmes.com][2])

Но полноценного **AI-native DLP продукта почти нет**.

---

## Как может выглядеть продукт

**AI Data Firewall**

архитектура:

```
Browser
Slack
Notion
Email
Jira
VSCode
        ↓
AI DLP proxy
        ↓
LLM providers
```

Функции:

### 1️⃣ Prompt inspection

```
User prompt:
"Вот база клиентов..."

→ detect PII
→ block
```

---

### 2️⃣ Data fingerprinting

Система знает:

```
company secrets
source code
customer data
```

Если это отправляют в AI → блок.

---

### 3️⃣ Reversible anonymization

```
John Smith → USER_89421
Account #448912 → ACCOUNT_71
```

AI получает **анонимные данные**,
а компания может восстановить.

Это почти никто не делает.

---

### 4️⃣ Shadow AI discovery

Система показывает:

```
Employees using:
- ChatGPT
- Claude
- Perplexity
- Midjourney
```

Dashboard:

```
Top risky users
Departments leaking data
AI usage analytics
```

---

## Почему это может стать $100M+

Потому что это **замена DLP**.

DLP рынок:

```
$4B+
```

Но DLP не работает для AI.

---

# Ниша №2 — Agent Security (Agent Firewall)

Это **самая большая будущая ниша**.

Сегодня security защищает **prompt**.

Но новая проблема — **AI agents**.

Пример:

```
LLM Agent
↓
calls tools
↓
- database
- slack
- email
- payment API
```

Если agent взломали → катастрофа.

---

## Реальная проблема

Prompt injection может заставить агента сделать:

```
Send customer database
Transfer money
Delete files
```

---

## Agent Firewall

архитектура:

```
User prompt
↓
Agent
↓
Tool call
↓
Agent Security Layer
↓
Tool
```

---

### функции

#### 1️⃣ tool authorization

```
LLM wants:
send_email()

policy:
❌ blocked
```

---

#### 2️⃣ risk scoring

```
Tool call risk: 82%
reason: external data
```

---

#### 3️⃣ sandbox execution

```
Agent code
→ run sandbox
```

---

#### 4️⃣ audit log

```
Agent actions:
- opened db
- exported data
```

---

## Почему это огромный рынок

AI agents будут в:

```
customer support
finance
sales
devops
```

Но security для них **почти отсутствует**.

Некоторые стартапы уже появляются — например компания Noma Security привлекла **$100M**, чтобы защищать предприятия от угроз, связанных с автономными AI-агентами. ([reuters.com][3])

Это подтверждает, что рынок только начинает формироваться.

---

# Ниша №3 — AI Security Observability (Splunk для LLM)

Сегодня компании не знают:

```
как используется AI
```

Нет аналитики:

```
Which prompts are risky
Which models leak data
Which teams use AI
```

---

## продукт

**AI observability platform**

Dashboard:

```
AI usage
Model costs
Security incidents
Prompt analytics
```

---

## почему рынок пустой

LLM gateways делают:

```
logs
```

но не делают:

```
AI intelligence
```

---

# Где сейчас VC инвестируют

| компания        | ниша           | funding |
| --------------- | -------------- | ------- |
| Prompt Security | GenAI security | $23M+   |
| Lakera          | AI firewall    | ~$30M   |
| HiddenLayer     | AI security    | ~$50M   |
| Protect AI      | MLSecOps       | ~$60M   |
| Noma Security   | agent security | $132M   |

---

# Самая сильная идея стартапа (комбинация)

Если объединить всё:

### AI Security Gateway + DLP + Agent Firewall

архитектура

```
Users
Apps
Agents
        ↓
AI Security Gateway
        ↓
policy engine
        ↓
LLM providers
```

---

### функции

* prompt firewall
* AI DLP
* reversible anonymization
* agent tool firewall
* observability
* compliance

---

# Реальный шанс на $100M стартап

Если делать **один из этих продуктов**:

### 1️⃣ AI DLP for LLM

самый быстрый enterprise рынок

### 2️⃣ Agent Security Firewall

самый большой будущий рынок

---

💡 **Моё честное мнение (после анализа рынка)**

Самая сильная идея сейчас:

```
AI DLP Proxy
```

потому что:

* enterprise боль
* понятный бюджет
* почти нет конкуренции

---

✅ Если хочешь, я могу ещё показать:

* **реальную архитектуру LLM security proxy (как строить продукт)**
* **10 функций, которые VC считают “must-have” для AI security стартапа**
* **3 стартапа AI security, которые могут стать unicorn в ближайшие 3 года**.

[1]: https://www.thesaasnews.com/news/prompt-security-raises-5-million-in-seed-round?utm_source=chatgpt.com "Prompt Security Raises $5 Million in Seed Round | The SaaS News"
[2]: https://www.finsmes.com/2024/01/prompt-security-raises-5m-in-seed-funding.html?utm_source=chatgpt.com "Prompt Security Raises $5M in Seed Funding - FinSMEs"
[3]: https://www.reuters.com/world/middle-east/israeli-cyber-startup-noma-security-raises-100-million-private-funding-round-2025-07-31/?utm_source=chatgpt.com "Israeli cyber startup Noma Security raises $100 million in private funding round"
