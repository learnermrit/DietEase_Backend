# 🍃 DietEase - Enterprise AI Health & Nutrition Platform

## 📖 Project Overview

DietEase is a next-generation, highly scalable backend architecture built with **Spring Boot** and **Spring AI**. It goes beyond standard CRUD operations by integrating Autonomous AI Agents equipped with Session Memory, Function Calling (Java Math Tools), and Retrieval-Augmented Generation (RAG) using **PostgreSQL + pgvector**.

### ✨ Core Enterprise Features

* **🧠 Dual-Agent RAG Architecture:** Separate Vector Stores for Nutrition Data and internal DevOps/Codebase debugging.

* **🌊 Real-Time Streaming (SSE):** Utilizes Spring WebFlux (`Flux<String>`) to stream AI responses word-by-word to the client.

* **🛠️ AI Function Calling:** The LLM can dynamically trigger native Java methods (e.g., `bmiCalculator`) for precise mathematical calculations during a chat.

* **🛡️ Enterprise Security:** Passwords hashed using industry-standard **BCrypt**.

* **🚦 API Rate Limiting:** Implemented **Bucket4j** to prevent API abuse (Max 3 AI requests per minute per user).

* **🧠 Session Memory:** Context-aware conversations using `InMemoryChatMemory`.

## 🚀 Getting Started

### Prerequisites

* Java 17 or higher

* Maven

* Docker & Docker Compose (for PostgreSQL + pgvector)

### Installation & Run

1. Clone the repository and navigate to the project root.

2. Start the Vector Database:

   ```bash
   docker-compose up -d
   ```

3. Run the Spring Boot application:

   ```bash
   ./mvnw spring-boot:run
   ```

## 📡 API Documentation & Postman Payloads
> **🔒 Authentication Note:** All endpoints (except Register and Login) are secured. You must first log in using the `/api/v1/auth/login` endpoint to receive your JWT token. Add this token to the headers of all subsequent requests as: `Authorization: Bearer <your_received_token>`

### 1. User Management

#### A. Create a New User

Registers a new user and securely hashes their password using BCrypt.

* **URL:** `POST http://localhost:8080/api/v1/auth/register` 

* **Headers:** `Content-Type: application/json`

* **Body:**

```json
{
  "fullName": "Mrityunjay Singh",
  "email": "mrityunjay@dietease.com",
  "phone": "+919876543210",
  "password": "SecurePassword123!",
  "role": "USER",
  "status": "ACTIVE"
}
```

#### B. User Login
Login using Email and Password
* **URL:** `POST http://localhost:8080/api/v1/auth/login` 
* **Headers:** `Content-Type: application/json`

* **Body:**
```JSON
{
    "email": "mrityunjay@dietease.com",
    "password": "SecurePassword123!"
}
```

### 2. The AI Nutritionist Agent

#### A. Teach the AI (RAG Ingestion)

Inject verified nutritional facts or recipes into the `pgvector` database.

* **URL:** `POST http://localhost:8080/api/v1/ai/ingest/nutrition`

* **Headers:** `Content-Type: application/json`

* **Body:**

```json
{
  "knowledge": "The 'DietEase Quantum Shake' contains 30g of whey protein, 1 banana, and almond milk. It is completely dairy-free and perfect for post-workout recovery."
}
```

#### B. Chat with the AI 

Ask the AI a question. It will search the vector database.

* **URL:** `POST http://localhost:8080/api/v1/ai/chat/nutrition?userId=mrityunjay-1`

* **Headers:** `Content-Type: application/json`

* **Body:**

```json
{
  "question": "I weigh 75kg and my height is 180cm. Calculate my BMI and recommend a dairy-free protein shake."
}
```


#### C. Chat with the AI (Streaming + Tools + Memory + Rate Limited)

Ask the AI a question. It will search the vector database, remember previous context using `userId`, trigger the BMI tool if required, and stream the response back using Server-Sent Events (SSE).

* **URL:** `POST /api/v1/ai/chat/nutrition/stream?userId=mrityunjay-1`

* **Headers:** `Content-Type: application/json`

* **Body:**

```json
{
  "question": "I weigh 75kg and my height is 180cm. Calculate my BMI and recommend a dairy-free protein shake."
}
```

* **Security Note:** Triggering this endpoint >3 times in 1 minute will activate the Bucket4j shield and return a rate-limit error.

### 3. The DevOps AI Lead

#### A. Ingest Architecture Code

Upload your Java codebase snippets so the AI can help you debug.

* **URL:** `POST /api/v1/ai/ingest/devops`

* **Headers:** `Content-Type: application/json`

* **Body:**

```json
{
  "knowledge": "The DietEase application uses Bucket4j for rate limiting. The configuration allows 3 requests per minute per user. It uses BCryptPasswordEncoder for saving users."
}
```

#### B. Chat with DevOps Lead

Ask internal architectural questions.

* **URL:** `POST /api/v1/ai/chat/devops?userId=dev-mrityunjay`

* **Headers:** `Content-Type: application/json`

* **Body:**

```json
{
  "question": "How many requests per minute does our rate limiter allow, and what hashing algorithm do we use for passwords?"
}
```

## 🛠️ Upcoming Roadmap (Distributed Scaling)

* [ ] **Phase 2:** High-Speed Caching (Redis) to prevent duplicate AI generation.

* [ ] **Phase 3:** Event-Driven Async Tasks (Kafka) for generating massive PDF meal plans.

* [ ] **Phase 4:** Cloud Native Deployment (Docker Swarm / Kubernetes & AWS).

*Built with passion and engineering rigor.*
