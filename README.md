# 🛒 MercArt

<div align="center">

**Full-Stack E-commerce Platform**

Frontend desarrollado con **React** y Backend construido con **Node.js + Express + MongoDB**.

Proyecto desarrollado como parte del programa **DEV.F**.

</div>

---

## 📖 Descripción

MercArt es una plataforma de comercio electrónico diseñada para ofrecer una experiencia moderna e intuitiva de compra en línea.

Este repositorio reúne los dos componentes principales del proyecto:

- 🎨 **Frontend** desarrollado con React.
- ⚙️ **Backend** desarrollado con Node.js, Express y MongoDB Atlas.

Cada componente puede ejecutarse de manera independiente y cuenta con su propia documentación.

---

# 📂 Estructura del repositorio

```
MerCart/
│
├── DevShop_Frontend/
│   ├── README.md
│   └── ...
│
├── DevShop_Backend/
│   ├── README.md
│   └── ...
│
└── README.md
```

---

# 🚀 Componentes

## 🎨 Frontend

Ubicación:

```
DevShop_Frontend/
```

### Tecnologías

- React 18
- React Router DOM
- React Hook Form
- Zod
- Lucide React
- React Icons
- CSS3
- Vite

### Funcionalidades principales

- Landing Page
- Catálogo de productos
- Autenticación
- Responsive Design
- Validación de formularios
- Navegación SPA

📄 Documentación completa:

```
DevShop_Frontend/README.md
```

---

## ⚙️ Backend

Ubicación:

```
DevShop_Backend/
```

### Tecnologías

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- Joi
- Multer
- Cloudinary

### Funcionalidades principales

- API REST
- CRUD de productos
- CRUD de categorías
- Validaciones
- Subida de imágenes
- Integración con MongoDB Atlas

📄 Documentación completa:

```
DevShop_Backend/README.md
```

---

# 🏗 Arquitectura

```text
                React Frontend
                       │
                  HTTP / JSON
                       │
                Express REST API
                       │
                  Mongoose ODM
                       │
                 MongoDB Atlas
```

---

# 🛠 Tecnologías del proyecto

| Frontend | Backend |
|-----------|----------|
| React | Node.js |
| React Router | Express |
| React Hook Form | MongoDB |
| Zod | Mongoose |
| CSS3 | Joi |
| Vite | Cloudinary |

---

# ▶️ Cómo ejecutar el proyecto

## 1. Clonar el repositorio

```bash
git clone https://github.com/rtkaleb/MerCart.git
```

Entrar al proyecto

```bash
cd MerCart
```

---

## 2. Ejecutar el Backend

```bash
cd DevShop_Backend
npm install
npm run dev
```

Servidor disponible en:

```
http://localhost:5000
```

---

## 3. Ejecutar el Frontend

En otra terminal:

```bash
cd DevShop_Frontend
npm install
npm run dev
```

Aplicación disponible en:

```
http://localhost:5173
```

---

# 📁 Organización

```
MerCart
│
├── DevShop_Backend
│
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── validators
│   └── seed
│
└── DevShop_Frontend
    ├── src
    │
    ├── components
    ├── pages
    ├── routes
    └── styles
```

---

# 🚧 Estado del proyecto

### Implementado

- ✔ Frontend completo
- ✔ Backend REST
- ✔ CRUD de productos
- ✔ CRUD de categorías
- ✔ Validaciones
- ✔ Integración Frontend ↔ Backend

### Próximas mejoras

- JWT Authentication
- Carrito de compras
- Órdenes
- Pasarela de pagos
- Panel de administración
- Testing

---

# 👥 Equipo

Proyecto desarrollado como parte del programa **DEV.F**.

---

# 📄 Licencia

Proyecto desarrollado con fines educativos.