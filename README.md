# 🚕 SIGETAX - Backend API RESTful

Backend desarrollado para el proyecto de titulación **SIGETAX**, un sistema de localización de unidades de taxi y cálculo transparente de tarifas en tiempo real para los municipios de Colima y Villa de Álvarez.

## 🛠️ Stack Tecnológico
*   **Entorno de ejecución:** Node.js (v18+)
*   **Framework:** Express.js (Arquitectura por capas)
*   **Base de Datos:** MySQL 8.0 (Desplegada en Railway)
*   **Seguridad:** JSON Web Tokens (JWT) y Bcrypt
*   **Validación de Datos:** Joi
*   **Geolocalización:** OpenStreetMap y OSRM (Open Source Routing Machine) con Fallback a Fórmula de Haversine.
*   **Documentación:** Swagger UI (OpenAPI 3.0)
*   **Despliegue:** Render (Cloud PaaS)

## 🚀 Características Principales (Requisitos Funcionales)
*   **RF01:** Autenticación segura con control de acceso basado en roles (Pasajero, Taxista, Admin).
*   **RF02:** Endpoint de telemetría para recibir coordenadas GPS en tiempo real.
*   **RF03:** Algoritmo determinista de tarifas basado en distancia vial real.
*   **RF04:** Búsqueda geoespacial de taxis disponibles en un radio de 5 km (Fórmula de Haversine en SQL).
*   **RF05:** Registro de alertas de pánico y generación de tokens para Share Tracking (Rastreo público).
*   **RF06 / RF07:** Endpoints para visualización de ficha del conductor y guardado de evaluaciones.

## ⚙️ Instalación y Ejecución Local

1. Clonar el repositorio e instalar dependencias:
   ```bash
   git clone https://github.com/cucugamer/sigetax-backend.git
   cd sigetax-backend
   npm install

🌐 Documentación de la API (Swagger)
Una vez que el servidor esté corriendo, puedes acceder a la documentación interactiva de la API en:
👉 http://localhost:3000/api-docs
(En producción: https://sigetax-backend.onrender.com/api-docs)

👨‍💻 Autores
Cesar Iván Aguilar Álvarez

Institución: Tecnológico Nacional de México - Instituto Tecnológico de Colima