project:
  name: Sudhaar_W
  description: >
    Sudhaar_W is a full-stack, multi-service web application built with a
    modular monorepo architecture. It includes separate frontends,
    backend APIs, and AI-powered services, designed for scalability,
    maintainability, and real-world usage.

overview:
  purpose: >
    The project is structured to support independent development and
    deployment of user-facing interfaces, admin dashboards, backend
    services, and AI/ML components.
  architecture: Monorepo with modular services

structure:
  root: Sudhaar_W
  directories:
    - name: admin_frontend
      description: Admin dashboard user interface
    - name: frontend
      description: Main user-facing frontend application
    - name: backend
      description: Core backend APIs, authentication, and database logic
    - name: ai_backend
      description: AI/ML services, experiments, and Jupyter notebooks

tech_stack:
  frontend:
    languages:
      - TypeScript
      - JavaScript
    tools:
      - Vite
      - React
  backend:
    runtime: Node.js
    framework: Express.js
    database: MongoDB
    authentication: JWT
    api_style: REST
  ai_backend:
    language: Python
    tools:
      - Jupyter Notebook
      - AI / ML Libraries

features:
  - Secure authentication and authorization
  - Admin dashboard for application management
  - User-facing frontend interface
  - AI-powered backend services
  - Modular and scalable architecture
  - Clean and maintainable codebase

environment_configuration:
  backend_env_variables:
    DATABASE_URL: your_database_url
    JWT_SECRET: your_jwt_secret
    PORT: 3000
    CLIENT_URL: http://localhost:5173
  notes:
    - Do not commit environment files to version control
    - Configure environment variables separately for each service

running_locally:
  backend:
    steps:
      - cd backend
      - npm install
      - npm run dev
  frontend:
    steps:
      - cd frontend
      - npm install
      - npm run dev
  admin_frontend:
    steps:
      - cd admin_frontend
      - npm install
      - npm run dev
  ai_backend:
    steps:
      - cd ai_backend
      - Run Python services or Jupyter notebooks as required

development_notes:
  - Each service can be developed and tested independently
  - Backend APIs are decoupled from frontend logic
  - AI backend integrates with the main backend when required
  - Architecture supports future Docker and cloud deployment

contributing:
  guidelines:
    - Fork the repository
    - Create a new feature branch
    - Commit changes with clear messages
    - Open a pull request for review

license:
  status: Unlicensed
  note: A license can be added based on project requirements

author:
  name: Aman
  github_username: oneman004
  github_profile: https://github.com/oneman004

extras:
  recommendations:
    - Add Docker configuration
    - Add CI/CD workflows
    - Add screenshots and documentation
    - Add deployment instructions

meta:
  repository_visibility: Public
  primary_language: TypeScript
  last_updated: Recently
