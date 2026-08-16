# Employee Management

React와 Spring Boot를 활용한 Full-Stack 직원 관리 웹 애플리케이션

### 📂 GitHub Repository

- 🖥️ **Frontend**: [GitHub Repository](https://github.com/chunhj/sb-employee-management-frontend.git)
- ⚙️ **Backend**: [GitHub Repository](https://github.com/chunhj/sb-employee-management.git)

## Project Overview

React와 Spring Boot를 활용하여 구현한 **Employee Management System**

생성, 조회, 수정, 삭제할 수 있는 CRUD 기능을 중심으로 구현했으며
React Frontend와 Spring Boot REST API Backend를 연동하여 PostgreSQL 데이터베이스의 직원 정보를 관리함.

## 🎯 Project Goal


```text
React
   ↓
REST API
   ↓
Spring Boot
   ↓
Spring Data JPA
   ↓
PostgreSQL
```

이 프로젝트의 목표는 CRUD 기능을 포함하여 위와 같은 
React Frontend와 Spring Boot Backend 간 REST API 통신부터 Database CRUD까지
<br>Full-Stack Application의 전체적인 구조와 데이터 흐름을 이해하고 직접 구현하는 것이다.

---

## 🛠 Tech Stack

### Frontend

| Technology         | Description         |
| ------------------ | ------------------- |
| React              | UI Library          |
| Vite               | Build Tool          |
| React Router       | Client-side Routing |
| Axios              | HTTP Client         |
| Bootstrap          | CSS / UI Framework  |
| NPM                | Package Management  |
| Visual Studio Code | IDE                 |

### Backend

| Technology      | Description       |
| --------------- | ----------------- |
| Spring Boot     | Backend Framework |
| Spring Data JPA | Data Access       |
| Hibernate       | ORM               |
| PostgreSQL      | Database          |
| Gradle          | Build Tool        |
| IntelliJ IDEA   | IDE               |

### Development Tools

* Git
* GitHub
* Chrome Talend API Tester

---

## Features

### Employee Management

* 직원 등록
* 직원 전체 목록 조회
* 특정 직원 조회
* 직원 정보 수정
* 직원 삭제

### Frontend

* React Component 기반 UI
* React Router를 이용한 페이지 라우팅
* Axios를 이용한 REST API 통신
* Bootstrap을 활용한 UI 구성
* 직원 목록 / 등록 / 수정 화면 구현

### Backend

* RESTful API 구현
* Controller / Service / Repository 계층 분리
* Spring Data JPA를 이용한 데이터베이스 연동
* Entity 기반 데이터 관리
* DTO를 통한 데이터 전달
* PostgreSQL 연동

---

## 🏗 Architecture

```text
┌─────────────────────────┐
│        React            │
│        Frontend         │
│                         │
│  Component / Router     │
└────────────┬────────────┘
             │
             │ HTTP / REST API
             ▼
┌─────────────────────────┐
│      Spring Boot        │
│        Backend          │
│                         │
│      Controller         │
│           ↓             │
│        Service          │
│           ↓             │
│       Repository        │
└────────────┬────────────┘
             │
             │ JPA / Hibernate
             ▼
┌─────────────────────────┐
│       PostgreSQL        │
│        Database         │
└─────────────────────────┘
```

### Application Flow

```text
User
 │
 ▼
React UI
 │
 │ HTTP Request
 ▼
Spring Boot REST API
 │
 ▼
Controller
 │
 ▼
Service
 │
 ▼
Repository
 │
 ▼
PostgreSQL
 │
 │ Response
 ▼
React UI
```

---

## 📂 Project Structure

### Backend

```text
backend
├── src
│   └── main
│       ├── java
│       │   └── ...
│       │       ├── controller
│       │       ├── dto
│       │       ├── entity
│       │       ├── exception
│       │       ├── mapper
│       │       ├── repository
│       │       └── service
│       │
│       └── resources
│           └── application.properties
│
└── build.gradle
```

### Frontend

```text
frontend
├── src
│   ├── components
│   │   ├── EmployeeComponent.jsx
│   │   ├── ListEmployeeComponent.jsx
│   │   ├── HeaderComponent.jsx
│   │   └── FooterComponent.jsx
│   │
│   ├── service
│   │   └── EmployeeService.js
│   │
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── public
├── package.json
└── vite.config.js
```

---

## 🔌 REST API

| Method | Endpoint              | Description |
| ------ | --------------------- | ----------- |
| GET    | `/api/employees`      | 전체 직원 조회    |
| GET    | `/api/employees/{id}` | 특정 직원 조회    |
| POST   | `/api/employees`      | 직원 등록       |
| PUT    | `/api/employees/{id}` | 직원 수정       |
| DELETE | `/api/employees/{id}` | 직원 삭제       |

### Create Employee

```http
POST /api/employees
Content-Type: application/json
```

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com"
}
```

---

## ⚙️ Requirements

* Java 17+
* Node.js 18+
* PostgreSQL 17
* npm

---

## Getting Started

### 1. Clone Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd employee-management
```

### 2. PostgreSQL 설정

PostgreSQL에서 데이터베이스를 생성한 후 Spring Boot의 설정 파일에 데이터베이스 정보를 입력

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/employee_db
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

> 실제 데이터베이스 비밀번호와 같은 민감한 정보는 GitHub에 업로드 X

### 3. Run Backend

```bash
cd backend
```

Gradle을 이용하여 Spring Boot 애플리케이션 실행

```bash
./gradlew bootRun
```

Windows:

```bash
gradlew.bat bootRun
```

Backend:

```text
http://localhost:8080
```

### 4. Run Frontend

```bash
cd frontend
```

필요한 패키지 설치

```bash
npm install
```

실행

```bash
npm run dev
```

Frontend:

```text
http://localhost:3030
```

---

## 🗄️ Database

```text
PostgreSQL
└── employee_db
    └── employees
        ├── id
        ├── first_name
        ├── last_name
        └── email
```

---

## 📚 What I Learned

Full-Stack Web Application Flow

* Spring Boot를 이용한 REST API 개발
* Spring Data JPA를 활용한 데이터베이스 접근
* Controller → Service → Repository 계층 구조 이해
* Entity와 DTO를 활용한 데이터 관리
* React Component 기반 UI 개발
* React Router를 이용한 SPA 페이지 구성
* Axios를 활용한 HTTP 통신
* React와 Spring Boot REST API 연동
* PostgreSQL 데이터베이스 연동
* Frontend와 Backend 간 데이터 흐름 이해
* CRUD 기능의 전체적인 구현 과정

---

## Future Improvements

* [ ] Spring Security를 이용한 로그인 및 인증
* [ ] JWT 기반 인증 및 인가
* [ ] 사용자 권한(Role) 관리
* [ ] 직원 검색 및 필터 기능
* [ ] Pagination
* [ ] Global Exception Handling
* [ ] Validation 추가
* [ ] 테스트 코드 작성
* [ ] Docker를 이용한 배포 환경 구성
* [ ] Cloud 환경 배포

---
