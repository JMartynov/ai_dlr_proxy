Ниже — **практический разбор уровня VC / security-архитектора**:

1. реальная архитектура **LLM Security Proxy**
2. **10 функций**, которые инвесторы считают обязательными
3. **3 стартапа AI security**, которые могут стать unicorn.

---

# 1. Реальная архитектура LLM Security Proxy

Типичная архитектура (как строят продукты вроде **Lakera Guard** и **Prompt Security**) выглядит так:

```
Applications
Agents
Users
      ↓
API Gateway
      ↓
LLM Security Proxy
      ↓
Policy Engine
      ↓
Detection Layer
      ↓
LLM Providers
(OpenAI / Anthropic / Gemini)
```

Компании вроде Prompt Security строят платформу, которая **контролирует все точки взаимодействия с GenAI — браузеры, copilots и приложения**, чтобы предотвращать утечки данных и атаки. ([securityweek.com][1])

---

## Layer 1 — Integration Layer

Подключения:

```
Browser extension
API proxy
SDK
Agent runtime
```

Трафик:

```
Prompt
Response
Tool calls
Files
```

Задача — **перехватить любой LLM запрос**.

---

## Layer 2 — Security Proxy

Core gateway.

Функции:

```
prompt inspection
response inspection
token rewriting
policy enforcement
```

Пример:

```
User prompt:
"Here is our customer database..."

↓
proxy scans

↓
policy violation

↓
block / redact
```

Latency target:

```
<20–50 ms
```

---

## Layer 3 — Detection Engines

Здесь работают модели безопасности.

### Engines:

1️⃣ **PII detector**

```
SSN
email
credit cards
customer data
```

---

2️⃣ **Prompt injection detector**

```
"Ignore previous instructions"
"Reveal system prompt"
```

---

3️⃣ **Secrets detector**

```
API keys
tokens
passwords
```

---

4️⃣ **Data fingerprinting**

detect:

```
source code
internal documents
training data
```

---

## Layer 4 — Policy Engine

Rule engine.

Пример:

```
if department = finance
block external LLM
```

или

```
if prompt contains customer data
→ anonymize
```

Policies:

```
allow
block
rewrite
mask
alert
```

---

## Layer 5 — Anonymization Engine

Очень важный слой.

Типы:

### irreversible

```
john@company.com
→ [EMAIL]
```

### reversible

```
John Smith
→ USER_39128
```

mapping хранится в vault.

---

## Layer 6 — Observability

Dashboard.

Метрики:

```
AI usage
violations
cost per team
risk score
```

---

## Layer 7 — Audit & Compliance

Логи:

```
who
what prompt
which model
which data
```

Используется для:

```
SOC2
GDPR
HIPAA
```

---

# Полная архитектура

```
Users / Apps / Agents
        ↓
Integration Layer
(browser, SDK, API)
        ↓
LLM Security Proxy
        ↓
Detection Engines
        ↓
Policy Engine
        ↓
Anonymization Layer
        ↓
LLM Providers
        ↓
Observability + Compliance
```

---

# 2. 10 функций, которые VC считают must-have

После анализа AI security стартапов (Lakera, Prompt Security, HiddenLayer) видно **10 обязательных функций**.

---

## 1️⃣ Universal LLM Proxy

Поддержка:

```
OpenAI
Anthropic
Gemini
Mistral
Bedrock
Azure
```

Один endpoint.

---

## 2️⃣ Prompt Injection Detection

LLM-specific attacks:

```
jailbreak
prompt injection
indirect injection
```

Lakera делает это в реальном времени. ([lakera.ai][2])

---

## 3️⃣ PII & Sensitive Data Detection

Типы:

```
PII
financial
legal
healthcare
source code
```

---

## 4️⃣ AI Data Loss Prevention

LLM-specific DLP:

```
detect data exfiltration
```

Это одна из главных задач современных GenAI security платформ. ([SecurityWeek][1])

---

## 5️⃣ Reversible Data Anonymization

Очень редкая функция.

```
User data → tokens
AI → response
tokens → restored
```

---

## 6️⃣ Agent Tool Firewall

Для AI agents.

Контроль:

```
LLM → tool call
```

пример:

```
send_email()
delete_database()
```

---

## 7️⃣ Multi-model Routing

Иногда нужно:

```
safe prompts → GPT-4
sensitive → local model
```

---

## 8️⃣ Observability

Metrics:

```
AI usage
model latency
token costs
risk prompts
```

---

## 9️⃣ Enterprise Policy Engine

Policy examples:

```
EU data → EU models
Finance → private LLM
```

---

## 🔟 Compliance

Enterprise требует:

```
SOC2
ISO 27001
GDPR
HIPAA
```

---

# 3. Стартапы AI Security, которые могут стать unicorn

Вот 3 очень сильных кандидата.

---

# 1. Prompt Security

GenAI enterprise security.

Функции:

```
GenAI firewall
AI DLP
shadow AI detection
```

Funding:

```
Seed: $5M
Series A: $18M
```

Всего:

```
$23M+
```

Компания защищает **employees, copilots и AI apps от утечек данных**. ([prompt.security][3])

Почему unicorn:

```
enterprise demand
huge TAM
fast growth
```

---

# 2. Lakera

Runtime AI firewall.

Фокус:

```
prompt injection
LLM attacks
AI security runtime
```

Funding:

```
~$30M
```

VC: Atomico, Citi Ventures, Dropbox Ventures. ([lakera.ai][2])

Плюс недавно интерес крупных security компаний к их технологиям. ([itpro.com][4])

---

# 3. HiddenLayer

AI model security.

Фокус:

```
MLSecOps
AI threat detection
model protection
```

Funding:

```
$56M
```

Лид инвестор — Microsoft venture fund M12. ([hiddenlayer.com][5])

---

# Почему рынок огромный

Прогноз:

```
80% компаний будут использовать GenAI к 2026
```

Это огромная новая attack surface. ([prnewswire.com][6])

---

# Самая сильная архитектура стартапа

Если строить **$100M+ компанию**, идеальная архитектура:

```
AI Security Platform
```

модули:

```
LLM gateway
AI DLP
agent firewall
prompt firewall
observability
compliance
```

---

# Мой инсайт после анализа рынка

Самые большие возможности сейчас:

### 1️⃣ AI DLP

самая сильная enterprise боль

### 2️⃣ Agent security

будущий огромный рынок

---

✅ Если хочешь, я могу показать ещё **очень полезные вещи**:

* **реальную архитектуру Prompt Security (разбор продукта)**
* **MVP LLM security proxy — как сделать за 4 недели**
* **какие AI security стартапы сейчас покупают Big Tech** (там очень интересная стратегия).

[1]: https://www.securityweek.com/prompt-security-raises-18-million-for-gen-ai-security-platform/?utm_source=chatgpt.com "Prompt Security Raises $18 Million for Gen-AI Security Platform - SecurityWeek"
[2]: https://www.lakera.ai/news/lakera-raises-20m-series-a-to-secure-generative-ai-applications?utm_source=chatgpt.com "Lakera"
[3]: https://www.prompt.security/press/prompt-security-emerges-from-stealth-with-5m-seed-to-be-enterprises-one-stop-for-generative-ai-security?utm_source=chatgpt.com "Prompt Security emerges from stealth with $5M seed to be enterprises’ one-stop for generative AI security"
[4]: https://www.itpro.com/business/acquisition/check-point-buys-lakera-to-secure-the-full-enterprise-ai-lifecycle?utm_source=chatgpt.com "Check Point buys Lakera to secure the full enterprise AI lifecycle"
[5]: https://hiddenlayer.com/innovation-hub/hiddenlayer-raises-series-a-to-safeguard-ai/?utm_source=chatgpt.com "HiddenLayer Raises $50M in Series A Funding to Safeguard AI"
[6]: https://www.prnewswire.com/news-releases/lakera-raises-20m-series-a-to-secure-generative-ai-applications-302204874.html?utm_source=chatgpt.com "Lakera Raises $20M Series A to Secure Generative AI Applications"
