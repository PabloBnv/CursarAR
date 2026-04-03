# CursarAR

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?style=flat-square&logo=spring&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?style=flat-square&logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

> Marketplace de cursos online estilo Hotmart/Udemy. Profesores crean y venden sus cursos, certificación a cargo del docente.

## Demo

🚧 Proyecto en desarrollo

## Características

- 🔐 Autenticación JWT + OAuth2 (Google)
- 👥 3 roles: Admin, Profesor, Alumno
- 📚 CRUD completo de cursos con módulos y lecciones
- 🎥 Soporte para videos, texto, PDF y quizzes
- 💳 Checkout demo (simula MercadoPago, Stripe, PayPal)
- 📊 Tracking de progreso por estudiante
- ⭐ Reviews y calificaciones
- 📜 Generación de certificados (PDF)
- 🔴 Streaming en vivo (Fase 2)

## Stack Tecnológico

### Backend
- **Framework**: Spring Boot 3.x
- **Java**: 21
- **Seguridad**: Spring Security + JWT + OAuth2
- **Persistencia**: Spring Data JPA + PostgreSQL
- **Validación**: Jakarta Bean Validation

### Frontend
- **Framework**: React 18 + TypeScript
- **Build**: Vite
- **Estilos**: Tailwind CSS + shadcn/ui
- **Estado**: Zustand + TanStack Query
- **Routing**: React Router 6

### Infraestructura
- **DB**: PostgreSQL 15 (Docker)
- **Deploy**: Railway (backend) + Dreamhost (frontend)

## Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                              │
│                   React + TypeScript                        │
│                  localhost:5173                            │
└────────────────────────────┬────────────────────────────────┘
                             │ REST API
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                        BACKEND                               │
│                   Spring Boot 3.x                           │
│                   localhost:8080                            │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    BASE DE DATOS                             │
│                   PostgreSQL 15                              │
│                   localhost:5432                            │
└─────────────────────────────────────────────────────────────┘
```

##快速开始

### Prerequisites

- Java 21
- Node.js 20+
- Docker + Docker Compose

### 1. Clonar el repositorio

```bash
git clone https://github.com/PabloBnv/CursarAR.git
cd CursarAR
```

### 2. Iniciar PostgreSQL

```bash
docker-compose up -d
```

### 3. Backend

```bash
cd backend
./mvnw spring-boot:run
```

API disponible en: http://localhost:8080

### 4. Frontend

```bash
cd frontend
npm install
npm run dev
```

App disponible en: http://localhost:5173

## Estructura del Proyecto

```
CursarAR/
├── backend/                    # Spring Boot
│   └── src/main/java/com/cursarar/
│       ├── config/            # Security, CORS, JWT
│       ├── auth/              # Login, Register, OAuth2
│       ├── user/              # User, Role entities
│       ├── course/            # Course, Module, Lesson
│       ├── enrollment/       # Purchases demo
│       └── common/           # DTOs, exceptions
│
├── frontend/                   # React
│   └── src/
│       ├── pages/             # Login, Register, Dashboard, etc.
│       ├── components/        # UI components
│       ├── hooks/             # Custom hooks
│       ├── services/          # API calls
│       └── stores/            # Zustand
│
├── docker-compose.yml          # PostgreSQL
├── README.md
└── CONTRIBUTING.md
```

## API Endpoints

### Auth
| Method | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Registro de usuario |
| POST | `/api/v1/auth/login` | Login (retorna JWT) |
| POST | `/api/v1/auth/refresh` | Refrescar token |
| GET | `/api/v1/auth/oauth2/google` | OAuth2 Google |

### Users
| Method | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/users/me` | Perfil del usuario actual |
| PUT | `/api/v1/users/me` | Actualizar perfil |
| GET | `/api/v1/users/{id}` | Ver perfil público |

### Courses
| Method | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/courses` | Listar cursos (filtros) |
| GET | `/api/v1/courses/{id}` | Detalle de curso |
| POST | `/api/v1/courses` | Crear curso (Profesor) |
| PUT | `/api/v1/courses/{id}` | Editar curso |
| DELETE | `/api/v1/courses/{id}` | Eliminar curso |

### Enrollments
| Method | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/enrollments` | Inscribirse a curso |
| GET | `/api/v1/enrollments/my` | Mis cursos |
| GET | `/api/v1/enrollments/{id}/progress` | Progreso |

## Roadmap

- [ ] FASE 1: Autenticación y Usuarios
- [ ] FASE 2: Dashboard Profesor
- [ ] FASE 3: Catálogo y Landing
- [ ] FASE 4: Player y Progreso
- [ ] FASE 5: Reviews y Certificados
- [ ] FASE 6: Streaming en vivo

## Contribuir

Ver [CONTRIBUTING.md](CONTRIBUTING.md)

## Licencia

MIT - ver [LICENSE](LICENSE)
