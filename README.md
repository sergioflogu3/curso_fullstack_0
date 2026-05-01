# 🚀 Proyecto Express + Prisma

Plantilla base para iniciar un proyecto backend con **Node.js**, **Express.js** y **Prisma ORM**.  
Ideal para construir APIs REST modernas conectadas a bases de datos como PostgreSQL, MySQL, SQL Server o SQLite.

---

## 📌 Tecnologías utilizadas

- **Node.js**
- **Express.js**
- **Prisma ORM**
- **JavaScript / TypeScript** (según configuración)
- **dotenv**
- **Nodemon** (desarrollo)

---

## 📂 Estructura sugerida del proyecto

```bash
mi-proyecto/
│── prisma/
│   └── schema.prisma
│── src/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── middlewares/
│   ├── config/
│   └── app.js
│── .env
│── package.json
│── README.md
```


## ⚙️ Instalación inicial

```bash
# 1️⃣ Crear proyecto Node.js
npm init -y

# 2. Instalar dependencias:
npm install express pg dotenv
npm install -D nodemon

# 3. Crear archivo .env (NUNCA subir a git):
DATABASE_URL=postgresql://usuario:password@localhost:5432/taskflow
PORT=3000

```

## 📮 Endpoints iniciales

| Método | Ruta        | Descripción         |
| ------ | ----------- | ------------------- |
| GET    | `/`         | Estado del servidor |
| GET    | `/health`   | Conexion a la BD   |

