<!-- ================= PROFILE HEADER ================= -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:11998E,100:38EF7D&height=220&section=header&text=KOUSHIK%20REDDY&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=Java%20Backend%20Developer%20%7C%20Spring%20Boot%20%7C%20Microservices&descAlignY=60&descSize=17" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=1000&color=38EF7D&center=true&vCenter=true&width=750&lines=Java+Backend+Developer;Building+Scalable+Backend+Systems;Spring+Boot+%7C+Microservices+%7C+Kafka;Exploring+Distributed+Systems+%26+System+Design;Designing+Reliable+Backend+Applications" />

</div>

---

<div align="center">

> "Great software is built through thoughtful engineering and continuous learning."

### ⚡ DESIGN. DEVELOP. SCALE. REPEAT. ⚡

</div>

---

## 👨‍💻 About Me

<img align="right" alt="Coding" width="180" src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif"/>

Application Developer at **IBM** and former Backend Engineer Intern at **Oxyzo Financial Services**.

Passionate about Java backend development, scalable application architecture, and distributed systems.

- 💻 Focused on Java and Spring Boot development.
- 🏗 Interested in Microservices and Distributed Systems.
- 🔄 Exploring event-driven architecture and asynchronous processing.
- 🔐 Interested in application security and authentication.
- 📊 Building applications involving databases, caching and messaging.
- 📚 Continuously strengthening backend engineering and system design fundamentals.

<br clear="right"/>

---

## 🛠️ Technical Arsenal

<div align="center">

### Programming Languages

<img src="https://skillicons.dev/icons?i=java,js,mysql" />

### Backend Development

<img src="https://skillicons.dev/icons?i=spring,hibernate,maven" />

### Databases & Messaging

<img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,kafka,rabbitmq" />

### Cloud & Developer Tools

<img src="https://skillicons.dev/icons?i=aws,docker,git,github,postman,idea" />

### AI Integration

<img src="https://img.shields.io/badge/Google%20Gemini-AI%20Integration-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/Grok-AI%20Integration-000000?style=for-the-badge"/>

</div>

---

## 🚀 Featured Projects

### 01. 🎬 Netflix-Style Adaptive Bitrate Video Streaming Platform

<div align="center">

<img src="https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=openjdk"/>
<img src="https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?style=flat-square&logo=springboot"/>
<img src="https://img.shields.io/badge/Apache%20Kafka-Event%20Driven-231F20?style=flat-square&logo=apachekafka"/>
<img src="https://img.shields.io/badge/Redis-Caching-DC382D?style=flat-square&logo=redis"/>
<img src="https://img.shields.io/badge/AWS%20S3-Storage-569A31?style=flat-square&logo=amazons3"/>

</div>

An event-driven, microservices-based video streaming platform that asynchronously processes uploaded videos into multiple HLS quality levels.

**Key Engineering Highlights**

- Four independently organized Spring Boot microservices.
- Kafka-based asynchronous communication between upload and encoding workflows.
- FFmpeg-powered video transcoding into 1080p, 720p, 480p and 360p.
- HLS playlist (`.m3u8`) and media segment (`.ts`) generation.
- AWS S3 for original video and encoded asset storage.
- Redis caching for streaming URLs and duplicate-encoding checks.
- Time-limited S3 pre-signed URLs for secure content delivery.
- PostgreSQL for persistent video metadata.

**Architecture Flow**

`Content Service → Video Service → Kafka → Encoding Service → Streaming Service`

🔗 **[Explore Video Streaming Backend](https://github.com/patilkoushik123/Video-Streaming_Backend_Scalable)**

---

### 02. 🏋️ Fitness Activity Intelligence Platform

<div align="center">

<img src="https://img.shields.io/badge/Java-Spring%20Boot-orange?style=flat-square&logo=openjdk"/>
<img src="https://img.shields.io/badge/RabbitMQ-Messaging-FF6600?style=flat-square&logo=rabbitmq"/>
<img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql"/>
<img src="https://img.shields.io/badge/MongoDB-NoSQL-47A248?style=flat-square&logo=mongodb"/>
<img src="https://img.shields.io/badge/Keycloak-Security-4D4D4D?style=flat-square&logo=keycloak"/>

</div>

A microservices-based fitness platform combining activity tracking, distributed service communication, polyglot persistence and AI-powered recommendations.

**Key Engineering Highlights**

- API Gateway using Spring Cloud Gateway.
- Service discovery using Netflix Eureka.
- Centralized configuration using Spring Cloud Config.
- User Service with PostgreSQL.
- Activity Service with MongoDB.
- RabbitMQ for asynchronous activity event processing.
- AI Service integrating Grok API for fitness recommendations.
- Keycloak-based OAuth2 and JWT authentication architecture.
- Separation of core activity processing from AI integration.

**Architecture Flow**

`API Gateway → User Service / Activity Service → RabbitMQ → AI Service`

🔗 **[Explore Fitness Microservices](https://github.com/patilkoushik123/Fitness-MicroServices-SpringBoot)**

---

### 03. 🧠 AI Research Assistant – Chrome Extension

<div align="center">

<img src="https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=openjdk"/>
<img src="https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?style=flat-square&logo=springboot"/>
<img src="https://img.shields.io/badge/Gemini-AI-4285F4?style=flat-square&logo=googlegemini"/>
<img src="https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=flat-square&logo=javascript"/>

</div>

An AI-powered Chrome Extension with a Spring Boot backend that simplifies research and learning through intelligent content processing.

**Key Engineering Highlights**

- Spring Boot backend integrated with Gemini AI.
- REST API communication between Chrome Extension and backend.
- Web content summarization.
- Automated MCQ generation from selected content.
- Correct answer detection and detailed explanations.
- Contextual question answering.
- Multilingual input and output support.
- Save and download generated results.

🔗 **[Explore AI Research Assistant](https://github.com/patilkoushik123/Advanced-Extension)**

---

### 04. 🧩 Java Low-Level Design

<div align="center">

<img src="https://img.shields.io/badge/Java-Programming-orange?style=flat-square&logo=openjdk"/>
<img src="https://img.shields.io/badge/OOP-Design%20Principles-blue?style=flat-square"/>
<img src="https://img.shields.io/badge/Design%20Patterns-Software%20Engineering-11998E?style=flat-square"/>

</div>

Exploring practical object-oriented design, reusable components and software engineering principles using Java.

**Key Focus Areas**

- Object-Oriented Programming.
- SOLID principles.
- Singleton Design Pattern.
- Factory Design Pattern.
- Builder Design Pattern.
- Modular and maintainable application design.
- Reusable software components.

🔗 **[Explore Low-Level Design](https://github.com/patilkoushik123/Low_Level_Design)**

---

## 🏗️ Backend Engineering Concepts

<div align="center">

<img src="https://img.shields.io/badge/Architecture-Microservices-11998E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Communication-Event--Driven-38EF7D?style=for-the-badge"/>
<img src="https://img.shields.io/badge/API-RESTful-11998E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Design-System%20Design-38EF7D?style=for-the-badge"/>

</div>

- Distributed service communication
- Asynchronous event processing
- REST API development
- Database design and persistence
- Authentication and authorization
- Caching strategies
- Cloud object storage
- Object-oriented design
- Application integration

---

## 📊 GitHub Analytics

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=patilkoushik123&show_icons=true&theme=tokyonight&hide_border=true"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=patilkoushik123&layout=compact&theme=tokyonight&hide_border=true"/>

<br/>

<img width="75%" src="https://streak-stats.demolab.com?user=patilkoushik123&theme=tokyonight&hide_border=true"/>

</div>

---

## 📈 Contribution Activity

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=patilkoushik123&theme=tokyo-night&hide_border=true" width="100%"/>

</div>

---

## 📚 Currently Exploring

- Advanced Java and JVM Internals
- Spring Boot and Spring Security
- Microservices Architecture
- Apache Kafka and Distributed Systems
- Low-Level Design (LLD)
- High-Level Design (HLD)
- System Design and Scalability
- Backend Performance Optimization

---

## 🤝 Connect With Me

<div align="center">

<a href="https://www.linkedin.com/in/patil-koushik-reddy/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="https://github.com/patilkoushik123">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

</div>

---

<div align="center">

### ⚡ Building scalable backend systems, one commit at a time.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38EF7D,50:11998E,100:0F2027&height=120&section=footer" width="100%"/>

</div>
