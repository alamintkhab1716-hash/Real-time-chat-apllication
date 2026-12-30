
# Real-Time Chat Application

A secure, real-time one-to-one chat application built with **Java, Spring Boot, WebSockets (STOMP), and MongoDB**, featuring client-side **AES-256-GCM encryption** so messages remain private from end to end.

## Chat Interface
![Chat Interface](<img width="932" height="997" alt="image" src="https://github.com/user-attachments/assets/3ddadb38-c392-458c-8241-75fe3a256819" />
)

## Architecture & Workflow
Messages are encrypted in the browser before being sent over WebSockets, routed through the Spring Boot server, persisted as ciphertext in MongoDB, and decrypted on the recipient's side.

### WebSocket Chat Flow
![WebSocket Chat Flow](<img width="662" height="965" alt="image" src="https://github.com/user-attachments/assets/4254c52a-ecce-46d3-9ed0-82200547a75b" />
)

### One-to-One Communication
![One-to-One Communication](<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/956781d1-2e60-4967-97ea-8cfebde2ae31" />
)

## Key Features
- **Client-Side Encryption:** Messages are encrypted directly in the browser using AES-256-GCM.
- **Real-Time Messaging:** Instant delivery using Spring Boot WebSocket (STOMP).
- **Secure Persistence:** Only encrypted ciphertext is stored in MongoDB.
- **Layered Architecture:** Clean separation across Controller, Service, and Repository layers.

## Tech Stack
- **Backend:** Java, Spring Boot, Spring WebSocket (STOMP)
- **Database:** MongoDB
- **Security:** AES-256-GCM (Client-Side)
- **Frontend:** HTML, CSS, JavaScript

## Getting Started

### Prerequisites
- Java 17+
- Maven
- MongoDB running locally on port `27017` (or Docker via `docker-compose.yml`)

### Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/alamintkhab1716-hash/Real-time-chat-apllication.git](https://github.com/alamintkhab1716-hash/Real-time-chat-apllication.git)
   cd Real-time-chat-apllication
