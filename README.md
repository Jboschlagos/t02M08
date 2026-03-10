# Biblioteca API — CRUD REST con Express y File System

API REST desarrollada con Node.js + Express que gestiona un catálogo de libros persistido en un archivo JSON local. Implementa operaciones CRUD completas usando lectura y escritura asíncrona con `fs/promises`.

---

## Tecnologías utilizadas

- **Node.js** — entorno de ejecución del servidor
- **Express** — framework para construir el servidor y las rutas REST
- **fs/promises** — módulo nativo de Node.js para lectura/escritura asíncrona de archivos
- **nodemon** — reinicio automático del servidor en desarrollo
- **Thunder Client** — pruebas de endpoints REST

---

## Estructura del proyecto

```
t02M08/
├── img/               → Capturas de pantalla de las pruebas
├── index.js           → Servidor Express con los 4 endpoints CRUD
├── catalogo.json      → Archivo de datos (persistencia local)
├── package.json       → Dependencias y scripts
├── .gitignore         → Archivos ignorados por Git
└── README.md          → Documentación del proyecto
```

---

## Endpoints disponibles

| Método | Ruta          | Descripción               | Status |
| ------ | ------------- | ------------------------- | ------ |
| GET    | `/libros`     | Retorna todos los libros  | 200    |
| POST   | `/libros`     | Crea un nuevo libro       | 201    |
| PUT    | `/libros/:id` | Actualiza un libro por id | 200    |
| DELETE | `/libros/:id` | Elimina un libro por id   | 200    |

---

## Formato de respuestas

```json
// Éxito
{ "ok": true, "data": { } }

// Error
{ "ok": false, "mensaje": "descripción del error" }
```

---

## Instalación y uso

**1. Clonar el repositorio**

```bash
git clone
cd t02M08
```

**2. Instalar dependencias**

```bash
npm install
```

**3. Iniciar el servidor en modo desarrollo**

```bash
npm run dev
```

El servidor quedará escuchando en `http://localhost:3000`

---

## Pruebas de endpoints

### GET /libros — Obtener todos los libros

![GET todos los libros](img/getAll.png)

---

### POST /libros — Crear un libro nuevo

![POST libro nuevo](img/postLibroNuevo.png)

---

### PUT /libros/:id — Actualizar libro por id

![PUT libro por id](img/PutLibroPorId.png)

---

### DELETE /libros/:id — Eliminar libro por id

![DELETE libro por id](img/deletePorId.png)

---

## Módulo

**Módulo 8 — Lección 2:** Servidor REST utilizando el framework Express  
Bootcamp Fullstack JavaScript — Desafío Latam
