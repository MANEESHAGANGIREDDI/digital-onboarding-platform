# 🏦 Digital Onboarding Platform — Banking Domain

> Backend services powering digital customer onboarding for YES BANK via Novopay Solutions.

---

## 📌 Project Overview

This project is a backend system that enables customers to digitally onboard and enroll in banking products without visiting a branch. Built for **YES BANK** through **Novopay Solutions**, the platform handles everything from customer data collection to document storage and verification workflows.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java (Core Java, J2EE) |
| Framework | Spring Boot, Spring MVC |
| Architecture | Microservices, REST APIs |
| ORM | Hibernate, JPA |
| Database | MySQL |
| Cloud Storage | AWS S3 |
| CI/CD | Jenkins |
| Testing | JUnit, Mockito, Swagger |
| Tools | Git, Jira, Postman, Maven |
| Methodology | Agile / Scrum |

---

## 🎯 Problem It Solves

Traditional bank onboarding required customers to physically visit branches, submit paper documents, and wait days for approval. This platform digitizes the entire process — customers can onboard remotely in minutes, with documents stored securely on AWS S3.

---

## 👩‍💻 My Role & Contributions

- Designed and developed **RESTful APIs** to support end-to-end digital onboarding workflows
- Built backend services handling customer data collection and enrollment into banking products
- Performed **AWS S3 bucket migration** for secure document storage and retrieval
- Provided **production support** — resolved critical bugs and high-priority issues within SLA timelines
- Delivered **hotfix deployments** via Jenkins ensuring minimal downtime
- Optimized **SQL queries** improving backend performance and API response times
- Participated in **Agile sprints** collaborating with cross-functional teams including QA and DevOps

---

## 🔑 Key Highlights

- ✅ Integrated with YES BANK systems via secure REST APIs
- ✅ Microservices-based architecture for scalability
- ✅ AWS S3 for secure onboarding document management
- ✅ Zero SLA breaches on production issue resolution
- ✅ Performance-optimized SQL queries for faster API responses

---

## 📂 Project Structure

```
digital-onboarding/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── controller/       # REST API controllers
│   │   │   ├── service/          # Business logic layer
│   │   │   ├── repository/       # Database access layer
│   │   │   ├── model/            # Entity classes
│   │   │   └── config/           # App & security config
│   │   └── resources/
│   │       └── application.properties
│   └── test/                     # JUnit & Mockito test cases
├── pom.xml                        # Maven build file
└── README.md
```

---

## ⚙️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/digital-onboarding.git

# 2. Navigate to project directory
cd digital-onboarding

# 3. Build with Maven
mvn clean install

# 4. Run the application
mvn spring-boot:run

# 5. Access Swagger UI
http://localhost:8080/swagger-ui.html
```

---

## 🌐 API Endpoints (Sample)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/onboard/initiate` | Start customer onboarding |
| POST | `/api/v1/onboard/documents` | Upload KYC documents to S3 |
| GET | `/api/v1/onboard/status/{id}` | Check onboarding status |
| PUT | `/api/v1/onboard/complete` | Complete enrollment process |

---

## 👩‍🔧 Author

**Maneesha Gangireddi**
Java Backend Developer | 5+ Years Experience
📧 gangireddimaneesha@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/maneesha-gangireddi-93a272187)
