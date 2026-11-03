# Luxdata API

Backend de Luxdata, un sistema de gestión hotelera. Proyecto universitario en el que fui desarrollador backend, product manager y líder del equipo.

## Qué incluye

- Rutas de reservas (`/reservacion`) y de la operación del hotel.
- Usuarios con autenticación por JWT y contraseñas cifradas con bcrypt (`/users`).
- Módulo de auditoría.
- Validación de datos con Zod y pruebas con Jest.

## Stack

Node.js · Express 5 · MySQL (mysql2) · JWT · bcrypt · Zod · Jest

## Estructura

```
controllers/   lógica de cada endpoint
models/        acceso a datos (MySQL)
routes/        definición de rutas
schemas/       validaciones con Zod
auditoria/     módulo de auditoría
test/          pruebas con Jest
```

## Cómo correrlo

1. `npm install`
2. Crea un archivo `.env` con `PORT` y los datos de conexión a MySQL.
3. `npm run dev`

Pruebas: `npm test`
