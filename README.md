# 📄 Resume Analyser AI

An AI-powered resume analysis REST API built with **Spring Boot 3.5.6**, **Java 21**, **Spring AI 1.0.3**, and **Apache Tika 2.9.2**. Upload any resume file (PDF, DOCX, DOC, TXT) and get back a structured AI analysis — key skills, quality score, improvement suggestions, and ATS (Applicant Tracking System) compatibility check against a job description.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [How It Works](#-how-it-works)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [API Endpoints](#-api-endpoints)
- [Request & Response Examples](#-request--response-examples)
- [Frontend Integration](#-frontend-integration)
- [Supported File Formats](#-supported-file-formats)
- [Possible Improvements](#-possible-improvements)
- [Author](#-author)

---

## 📖 Overview

Resume Analyser is a lightweight Spring Boot microservice with two AI-powered endpoints:

1. **`/api/resume/analyze`** — Upload a resume. Get back key skills, a quality score (1–10), three improvement suggestions, and a professional summary — all as structured JSON from OpenAI GPT.

2. **`/api/resume/ats-check`** — Upload a resume and paste a job description. Get back an ATS compatibility score (0–100), matched keywords, missing keywords, and a summary — exactly like a real Applicant Tracking System would evaluate you.

Apache Tika handles all file parsing (PDF, DOCX, images etc.), and Spring AI handles the OpenAI integration with zero boilerplate.

---

## ✨ Features

- 📑 Accepts PDF, DOCX, DOC, TXT, and many other formats via Apache Tika
- 🤖 Powered by OpenAI GPT via Spring AI 1.0.3 — no raw HTTP boilerplate
- 📊 Resume quality score (1–10) with 3 concrete improvement points
- 🎯 ATS score (0–100) with matched and missing keyword analysis
- 🌐 CORS enabled for all origins — plug in any frontend
- 💾 Stateless — no database needed
- ⚙️ Configurable file size limits (default: 10 MB per file)
- 🔒 API key loaded from environment variable — no hardcoded secrets
- 🔄 Easy model switching — change from GPT-4o to any other model in one property

---

## 🛠 Tech Stack

| Layer              | Technology                                        |
|--------------------|---------------------------------------------------|
| Language           | Java 21                                           |
| Framework          | Spring Boot 3.5.6                                 |
| AI Integration     | Spring AI 1.0.3 (`spring-ai-starter-model-openai`)|
| AI Model           | OpenAI GPT (default model from API key)           |
| Document Parsing   | Apache Tika 2.9.2 (core + parsers-standard-package)|
| Web                | Spring MVC (`spring-boot-starter-web`)            |
| Build Tool         | Maven                                             |

---

## 🔄 How It Works

### Resume Analysis Flow

```
1. Client uploads resume file  →  POST /api/resume/analyze
2. Apache Tika detects format  →  extracts plain text from file
3. Text injected into prompt   →  structured JSON instructions for GPT
4. Spring AI calls OpenAI      →  POST api.openai.com/v1/chat/completions
5. GPT returns JSON analysis   →  keySkills, resumeQuality, improvements, summary
6. Response wrapped in Map     →  {"analysis": "{ ... json ... }"}  →  client
```

### ATS Check Flow

```
1. Client uploads resume + job description  →  POST /api/resume/ats-check
2. Tika extracts resume text               →  job description is already a string
3. Both injected into ATS prompt           →  GPT acts as "expert ATS analyzer"
4. GPT scores keyword match                →  atsScore, matchedKeywords, missingKeywords, summary
5. Response wrapped in Map                 →  {"atsReport": "{ ... json ... }"}  →  client
```

### Why Apache Tika?

Tika is a universal document reader. It detects file format automatically using magic bytes (not file extension) and extracts all text content from PDF, Word, HTML, RTF, images with embedded text, and 1000+ other formats. A single `tika.parseToString(inputStream)` call handles any file your users upload.

### Why Spring AI?

Without Spring AI, you'd write raw HTTP calls, manually serialize JSON, handle authentication headers, and parse the complex OpenAI response structure. Spring AI collapses all of that into one fluent call: `chatClient.prompt().user(prompt).call().content()`. It also makes model-swapping trivial — change the dependency and properties, not the code.

---

## 🏗 Architecture

```
Client (Browser / Postman / Mobile)
             │
             │  POST multipart/form-data
             ▼
  ┌──────────────────────────┐
  │    ResumeController       │   @RestController, @CrossOrigin("*")
  │    /api/resume/**         │   @RequestMapping("/api/resume")
  └──────────┬───────────────┘
             │
  ┌──────────▼───────────────┐
  │    Apache Tika            │   tika.parseToString(file.getInputStream())
  │    (file → plain text)    │   Auto-detects format, extracts all text
  └──────────┬───────────────┘
             │  Plain text String
  ┌──────────▼───────────────┐
  │    Prompt builder         │   Java text block + .formatted(content)
  │    (text → prompt)        │   Strict JSON output instructions
  └──────────┬───────────────┘
             │  Formatted prompt
  ┌──────────▼───────────────┐
  │    Spring AI ChatClient   │   chatClient.prompt().user(prompt).call().content()
  │    (prompt → AI call)     │   Manages HTTP, auth, serialization
  └──────────┬───────────────┘
             │  HTTPS POST
             ▼
  ┌──────────────────────────┐
  │    OpenAI GPT API         │   api.openai.com/v1/chat/completions
  └──────────────────────────┘
```

---

## 📁 Project Structure

```
ResumeAnalyser/
├── pom.xml                                         # Spring AI + Tika dependencies
└── src/
    ├── main/
    │   ├── java/com/cfs/ResumeAnalyser/
    │   │   ├── ResumeAnalyserApplication.java      # @SpringBootApplication entry point
    │   │   └── ResumeController.java               # ALL logic — 2 endpoints, Tika, ChatClient
    │   └── resources/
    │       └── application.properties              # API key env var + file size config
    └── test/
        └── java/com/cfs/ResumeAnalyser/
            └── ResumeAnalyserApplicationTests.java # Context load test
```

---

## 📋 Prerequisites

- **Java 21+** — [Download from Adoptium](https://adoptium.net/)
- **Maven 3.8+** — [Download](https://maven.apache.org/)
- **OpenAI API Key** — [Get yours at platform.openai.com](https://platform.openai.com/api-keys)

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/mohitpawar61/ResumeAnalyser.git
cd ResumeAnalyser
```

### 2. Set Your OpenAI API Key

The app reads the key from the `OPEN_API_KEY` environment variable.

**Linux / macOS:**
```bash
export OPEN_API_KEY=sk-your-openai-api-key-here
```

**Windows Command Prompt:**
```cmd
set OPEN_API_KEY=sk-your-openai-api-key-here
```

**Windows PowerShell:**
```powershell
$env:OPEN_API_KEY="sk-your-openai-api-key-here"
```

> ⚠️ **Never hardcode your API key in `application.properties` or commit it to Git.**

### 3. Build and Run

```bash
mvn clean install
mvn spring-boot:run
```

Or pass the key inline:
```bash
mvn spring-boot:run -Dspring-boot.run.jvmArguments="-DOPEN_API_KEY=sk-your-key"
```

Or with the packaged JAR:
```bash
mvn clean package
java -DOPEN_API_KEY=sk-your-key -jar target/ResumeAnalyser-0.0.1-SNAPSHOT.jar
```

Application starts at: **`http://localhost:8080`**

---

## 🔧 Configuration

### `application.properties` — Full Reference

```properties
spring.application.name=ResumeAnalyser

# OpenAI API key — loaded from OPEN_API_KEY environment variable
spring.ai.openai.api-key=${OPEN_API_KEY}

# File upload size limits
spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=15MB
```

### Optional — Choose a Specific Model and Temperature

```properties
# Model selection (default if not set is the API key's default model)
spring.ai.openai.chat.options.model=gpt-4o

# Temperature — lower = more consistent JSON output (recommended for this use case)
spring.ai.openai.chat.options.temperature=0.3

# Token limit per response
spring.ai.openai.chat.options.max-tokens=1000
```

### Supported OpenAI Models

| Model           | Best For                  | Cost |
|-----------------|---------------------------|------|
| `gpt-4o`        | Best quality, fast        | $$   |
| `gpt-4`         | High accuracy             | $$$  |
| `gpt-3.5-turbo` | Fast, cost-effective      | $    |

---

## 📡 API Endpoints

### Resume Analysis

| Property        | Value                                  |
|-----------------|----------------------------------------|
| Method          | `POST`                                 |
| URL             | `/api/resume/analyze`                  |
| Content-Type    | `multipart/form-data`                  |
| Parameter       | `file` — resume file (PDF, DOCX, etc.) |
| Auth            | None                                   |
| Max file size   | 10 MB                                  |

### ATS Check

| Property        | Value                                       |
|-----------------|---------------------------------------------|
| Method          | `POST`                                      |
| URL             | `/api/resume/ats-check`                     |
| Content-Type    | `multipart/form-data`                       |
| Parameter 1     | `file` — resume file                        |
| Parameter 2     | `jd` — job description as plain text string |
| Auth            | None                                        |

---

## 📝 Request & Response Examples

### Resume Analysis

**cURL:**
```bash
curl -X POST http://localhost:8080/api/resume/analyze \
  -F "file=@/path/to/resume.pdf"
```

**Response:**
```json
{
  "analysis": "{
    \"keySkills\": [\"Java\", \"Spring Boot\", \"MySQL\", \"REST APIs\", \"Microservices\"],
    \"resumeQuality\": 7,
    \"improvements\": [
      \"Add measurable achievements with specific numbers and impact\",
      \"Include more detail in project descriptions — mention tech stack and outcomes\",
      \"Add a stronger professional summary at the top\"
    ],
    \"summary\": \"Strong backend developer profile with solid Java and Spring Boot experience. Good project variety but lacks quantifiable impact statements.\"
  }"
}
```

> **Note:** The `analysis` value is a JSON string. Parse it on the frontend: `JSON.parse(response.analysis)`

---

### ATS Check

**cURL:**
```bash
curl -X POST http://localhost:8080/api/resume/ats-check \
  -F "file=@/path/to/resume.pdf" \
  -F "jd=We are looking for a Java developer with Spring Boot, Kubernetes, Docker, REST APIs, MySQL, and CI/CD experience..."
```

**Response:**
```json
{
  "atsReport": "{
    \"atsScore\": 72,
    \"matchedKeywords\": [\"Java\", \"Spring Boot\", \"REST APIs\", \"MySQL\"],
    \"missingKeywords\": [\"Kubernetes\", \"Docker\", \"CI/CD\", \"Microservices\"],
    \"summary\": \"Your resume matches 72% of the job requirements. Strong Java and Spring Boot alignment, but the resume lacks DevOps-related keywords that appear prominently in the job description. Adding Docker and Kubernetes experience would significantly improve your ATS score.\"
  }"
}
```

---

## 🖥 Frontend Integration

### JavaScript / React

```javascript
// Resume analysis
async function analyzeResume(file) {
  const formData = new FormData();
  formData.append('file', file);

  const res = await fetch('http://localhost:8080/api/resume/analyze', {
    method: 'POST',
    body: formData
  });

  const data = await res.json();
  const analysis = JSON.parse(data.analysis); // parse the inner JSON string

  console.log('Quality score:', analysis.resumeQuality);    // 1-10
  console.log('Skills:', analysis.keySkills);               // ["Java", ...]
  console.log('Improvements:', analysis.improvements);      // [string, string, string]
  console.log('Summary:', analysis.summary);                // string
}

// ATS check
async function checkATS(file, jobDescription) {
  const formData = new FormData();
  formData.append('file', file);
  formData.append('jd', jobDescription);

  const res = await fetch('http://localhost:8080/api/resume/ats-check', {
    method: 'POST',
    body: formData
  });

  const data = await res.json();
  const report = JSON.parse(data.atsReport);

  console.log('ATS Score:', report.atsScore);               // 0-100
  console.log('Matched:', report.matchedKeywords);          // ["Java", ...]
  console.log('Missing:', report.missingKeywords);          // ["Docker", ...]
  console.log('Summary:', report.summary);
}
```

### CORS

CORS is configured with `@CrossOrigin("*")` on the controller — any frontend origin can call these APIs without additional configuration.

---

## 📂 Supported File Formats

Apache Tika with `tika-parsers-standard-package` supports 1000+ formats including:

| Format             | Extension(s)          |
|--------------------|-----------------------|
| PDF                | `.pdf`                |
| Microsoft Word     | `.docx`, `.doc`       |
| Plain text         | `.txt`                |
| Rich Text Format   | `.rtf`                |
| OpenDocument Text  | `.odt`                |
| HTML               | `.html`, `.htm`       |
| Microsoft Excel    | `.xlsx`, `.xls`       |
| PowerPoint         | `.pptx`, `.ppt`       |
| Images with text   | `.png`, `.jpg`, `.tiff` (basic OCR)|

---

## 🚀 Possible Improvements

| Priority | Improvement                                                                 |
|----------|-----------------------------------------------------------------------------|
| High     | Deserialize AI response into a typed DTO (not raw string in Map)            |
| High     | Add a service layer — move Tika and AI calls out of the controller          |
| Medium   | Streaming responses with `Flux<String>` for real-time token delivery        |
| Medium   | File type validation — reject non-document files before Tika parsing        |
| Medium   | Add MySQL + JPA to save analysis history per user                           |
| Medium   | Add cover letter generator endpoint using the same pattern                  |
| Low      | JWT authentication — link analyses to registered users                      |
| Low      | Rate limiting — prevent API key exhaustion from abuse                       |
| Low      | Add Swagger/OpenAPI docs (`springdoc-openapi-starter-webmvc-ui`)            |

---

## 👨‍💻 Author

**Mohit Pawar**
- GitHub: [@mohitpawar61](https://github.com/mohitpawar61)

---

## 📄 License

This project is for educational and development purposes.
