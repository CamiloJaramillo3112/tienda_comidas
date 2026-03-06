# 🛒 Tienda Comidas

Aplicación web para la gestión de una tienda de comidas, con **frontend** y **backend** conectados a una base de datos MySQL.

---

## 🚀 Tecnologías usadas
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express
- **Base de datos:** MySQL 9.3
- **Herramientas:** MySQL Workbench, Visual Studio Code

---

## 📂 Estructura del proyecto
TIENDA_COMIDAS/
│── backend/
│   ├── routes/
│   │   ├── productos.js
│   │   ├── clientes.js
│   │   └── usuarios.js
│   ├── scripts/
│   ├── index.js
│   └── package.json
│── frontend/
│   ├── dashboard/
│   ├── tienda/
│   │   ├── index.html
│   │   ├── listado-pro.html
│   │   ├── crear-cliente.html
│   │   ├── cart.html
│   │   ├── checkout.html
│   │   └── thankyou.html
│── .env
│── README.md

---

## ⚙️ Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/usuario/tienda_comidas.git
   cd tienda_comidas
npm install
DB_USER=root
DB_PASS=tu_contraseña
DB_HOST=localhost
DB_PORT=3306
PORT=3000
CREATE DATABASE tienda_db;

USE tienda_db;

CREATE TABLE productos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100),
  precio DECIMAL(10,2)
);

CREATE TABLE clientes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100),
  correo VARCHAR(100)
);

CREATE TABLE usuarios (
  id INT AUTO_INCREMENT PRIMARY KEY,
  usuario VARCHAR(50),
  clave VARCHAR(100)
);

-- Datos iniciales
INSERT INTO productos (nombre, precio) VALUES
('Hamburguesa Especial', 15000),
('Pizza Familiar', 30000),
('Perro Caliente', 12000);

INSERT INTO clientes (nombre, correo) VALUES
('Juan Pérez', 'juan@example.com'),
('María Gómez', 'maria@example.com');

INSERT INTO usuarios (usuario, clave) VALUES
('admin', 'admin123');


Ejecución
Inicia el servidor backend:
npm start

Abre el frontend en tu navegador:

frontend/tienda/index.html

Accede al dashboard en:

frontend/dashboard/

✅ Funcionalidades
Listado de productos

Registro de clientes

Carrito de compras

Checkout y confirmación de pedido

Dashboard para administración

👨‍💻 Autor
Proyecto desarrollado por Camilo.