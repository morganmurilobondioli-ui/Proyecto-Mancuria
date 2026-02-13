# 🛠 Sistema de Gestión para Taller Mecánico (SGTM)
## 📌 Descripción del Proyecto

El Sistema de Gestión para Taller Mecánico (SGTM) es una aplicación web desarrollada en Node.js cuyo objetivo es administrar de manera eficiente las operaciones internas de un taller mecánico.
Este sistema reemplaza soluciones de terceros por una alternativa local, personalizada y sin costos de suscripción, permitiendo al taller tener control total sobre su información y procesos.
El proyecto está diseñado para funcionar en red local, permitiendo acceso multiusuario dentro del establecimiento.

## 🎯 Propósito

El sistema tiene como finalidad:
Centralizar la información del taller.
Optimizar la gestión de clientes y vehículos.
Controlar órdenes de trabajo en tiempo real.
Administrar inventario de repuestos.
Automatizar facturación.
Reducir costos operativos al eliminar pagos mensuales por software externo.

## 🧩 Problema que Resuelve

Actualmente el taller depende de un software de terceros que:
Genera costos mensuales.
Limita la personalización.
No ofrece control total sobre la base de datos.
Este proyecto busca crear una solución propia que:
Sea completamente administrable.
Se adapte a las necesidades reales del taller.
Permita futuras mejoras sin restricciones externas.

## 🏗 Alcance del Sistema

El sistema incluirá los siguientes módulos:

## 🔐 1. Autenticación y Control de Acceso

Gestión de usuarios.
Roles (Administrador, Recepción, Mecánico).
Protección de rutas.
Manejo seguro de sesiones.

## 👥 2. Gestión de Clientes

Registro, edición y eliminación de clientes.
Historial de servicios.
Búsqueda rápida.

## 🚗 3. Gestión de Vehículos

Asociación cliente–vehículo.
Historial por placa.
Consulta detallada.

## 📋 4. Órdenes de Trabajo

Creación y seguimiento de órdenes.
Asignación de mecánicos.
Registro de servicios y repuestos.
Estados (Pendiente, En proceso, Finalizado).
Cálculo automático de totales.

## 📦 5. Inventario

Registro de repuestos.
Control de stock.
Descuento automático al utilizar repuestos.
Alertas de bajo inventario.

## 🧾 6. Facturación

Generación de comprobantes.
Exportación en PDF.
Numeración automática.

## 📊 7. Reportes

Ingresos por período.
Servicios más solicitados.
Repuestos más utilizados.
Clientes frecuentes.

## ⚙ Requisitos No Funcionales

El sistema debe cumplir con:
Seguridad en contraseñas (hash con bcrypt).
Control de acceso por roles.
Respuesta menor a 2 segundos.
Funcionamiento sin conexión a internet (red local).
Arquitectura modular y escalable.
Respaldo manual de base de datos.

## 🧱 Arquitectura Tecnológica

Backend: Node.js + Express
Base de Datos: MySQL
Arquitectura: MVC
Entorno: Servidor local (LAN)
Gestión de versiones: Git

## 🗄 Base de Datos

### Nombre de la base de datos:
taller_mecanico

### El modelo relacional incluirá tablas como:
usuarios
roles
clientes
vehiculos
ordenes
orden_detalle
inventario
facturas

## 🚀 Estado del Proyecto

Proyecto en fase de planificación y diseño.
Duración estimada: 4 meses
### Fases:
Análisis y diseño.
Desarrollo del núcleo.
Implementación de inventario y facturación.
Optimización y pruebas reales.
