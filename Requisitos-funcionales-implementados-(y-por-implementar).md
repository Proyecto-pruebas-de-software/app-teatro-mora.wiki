Usaremos esta wiki para tener un seguimiento para todos los integrantes de qué requisitos han sido implementados hasta ahora en nuestra aplicación, cuales faltan por implementar, este seguimiento cuando cada uno trabaja por su cuenta era necesario. _Favor de corregir en caso de cualquier inconsistencia._

---

### **Wiki Completa de Requisitos Implementados** (Frontend + Backend)

| RF  | Requisito                | Implementado | Componente Frontend | Backend | Notas |
|-----|--------------------------|--------------|---------------------|---------|-------|
| **RF1** | Registro de usuarios | **Sí** | `Registro.jsx` | `auth.js` | Validación completa de contraseña (8+ chars, mayúscula, número, carácter especial). |
| **RF2** | Autenticación | **Sí** | `InicioSesion.jsx` | `auth.js` | JWT con redirección a perfil. |
| **RF3** | Creación de eventos | **Sí** | `Eventos.jsx` (Admin) | `eventos.js` | Validación de fechas futuras. Falta verificar rol admin en backend. |
| **RF4** | Gestión de actores | **Sí** | `Actores.jsx` | `actores.js` | CRUD completo con permisos de admin. |
| **RF5** | Asignación de actores | **No** | - | - | Falta UI y endpoints. |
| **RF6** | Página de detalles | **Sí** | `Eventos.jsx` (Vista detalle) | `queries_eventos.js` | Muestra actores, foro y botón de cola. |
| **RF7** | Cola virtual | **Parcial** | `Cola.jsx` | - | UI completa pero falta implementar lógica de turnos en backend. |
| **RF8** | Turno de compra | **Parcial** | `Boletos.jsx` | - | UI de selección de asientos. Falta lógica de tiempo limitado. |
| **RF9** | Participación en foros | **Sí** | `Foro.jsx` | `mensajes.js` | CRUD con permisos. |
| **RF10**| Respuestas en foros | **No** | - | - | Solo mensajes planos (no jerárquicos). |
| **RF11**| Moderación del foro | **Parcial** | `Foro.jsx` (eliminar) | `mensajes.js` | Falta vista de reportes para admins. |
| **RF12**| Diseño responsive | **Sí** | Todos (MUI Grid) | - | Uso de Material-UI para layouts adaptables. |
