# Analisis de Requerimientos
 
## 1. Historias de Usuario
 
Las historias de usuario siguen el formato: **Como** `[rol]` **quiero** `[accion]` **para** `[beneficio]`
 
---
 
### Modulo: Gestion de Usuarios
 
| ID | Actor | Descripcion | Prioridad |
|----|-------|-------------|-----------|
| HU-01 | Cliente | Como cliente, quiero registrarme en la plataforma para poder realizar compras. | Alta |
| HU-02 | Cliente / Administrador | Como cliente, quiero iniciar sesion con mi correo y contrasena para acceder a mi cuenta. | Alta |
| HU-03 | Cliente | Como cliente, quiero recuperar mi contrasena por correo para no perder acceso a mi cuenta. | Alta |
| HU-04 | Cliente | Como cliente, quiero editar mi perfil para mantener mis datos actualizados. | Media |
| HU-05 | Cliente | Como cliente, quiero ver mi historial de compras para llevar un registro de mis pedidos anteriores. | Media |
 
#### Criterios de aceptacion
 
**HU-01 — Registro de usuario**
- El formulario valida nombre, correo, contrasena y confirmacion.
- El correo no puede estar duplicado en el sistema.
- Se muestra mensaje de exito y redirige al login.
- La contrasena requiere minimo 8 caracteres.
**HU-02 — Inicio de sesion**
- Credenciales incorrectas muestran error claro.
- Tras 5 intentos fallidos la cuenta se bloquea temporalmente.
- Redirige al catalogo tras login exitoso.
**HU-03 — Recuperacion de contrasena**
- Se envia enlace de recuperacion al correo registrado.
- El enlace expira en 30 minutos.
- Se puede establecer una nueva contrasena sin conocer la anterior.
**HU-04 — Editar perfil**
- Puede editar nombre, direccion, telefono y foto.
- El correo solo cambia con verificacion adicional.
- Los cambios se guardan con confirmacion visual.
**HU-05 — Historial de compras**
- Lista todos los pedidos con fecha, numero y estado.
- Permite ver el detalle de cada pedido.
- Muestra el monto total de cada compra.
---
 
### Modulo: Catalogo de Productos
 
| ID | Actor | Descripcion | Prioridad |
|----|-------|-------------|-----------|
| HU-06 | Cliente | Como cliente, quiero ver el catalogo de gorras para explorar los productos disponibles. | Alta |
| HU-07 | Cliente | Como cliente, quiero filtrar productos por categoria para encontrar rapidamente el tipo de gorra que busco. | Alta |
| HU-08 | Cliente | Como cliente, quiero buscar productos por nombre o categoria para encontrar una gorra especifica. | Alta |
| HU-09 | Cliente | Como cliente, quiero ver el detalle de un producto para conocer sus caracteristicas antes de comprar. | Alta |
 
#### Criterios de aceptacion
 
**HU-06 — Ver catalogo**
- Muestra imagen, nombre, precio y disponibilidad.
- Productos sin stock aparecen como "Agotado".
- La carga es menor a 3 segundos.
**HU-07 — Filtrar por categoria**
- Filtros disponibles: Deportiva, Urbana, Personalizada.
- Los filtros se pueden combinar.
- Resultado se actualiza sin recargar la pagina.
**HU-08 — Busqueda de productos**
- Busqueda en tiempo real o al presionar Enter.
- Si no hay resultados, muestra mensaje informativo.
- Insensible a mayusculas/minusculas.
**HU-09 — Detalle de producto**
- Muestra galeria de imagenes, descripcion, precio, tallas y stock.
- Tiene boton "Agregar al carrito".
- Muestra productos relacionados.
---
 
### Modulo: Sistema de Compras
 
| ID | Actor | Descripcion | Prioridad |
|----|-------|-------------|-----------|
| HU-10 | Cliente | Como cliente, quiero agregar productos al carrito para organizar mis compras antes de pagar. | Alta |
| HU-11 | Cliente | Como cliente, quiero completar el proceso de checkout para formalizar mi pedido. | Alta |
| HU-12 | Cliente | Como cliente, quiero simular el pago de mi pedido para completar la compra en el sistema. | Alta |
 
#### Criterios de aceptacion
 
**HU-10 — Carrito de compras**
- Puede modificar cantidades y eliminar productos.
- Subtotal actualizado en tiempo real.
- El carrito persiste si el usuario cierra y vuelve.
**HU-11 — Proceso de checkout**
- Solicita direccion de envio y metodo de pago.
- Muestra resumen antes de confirmar.
- Genera numero de pedido unico tras confirmar.
**HU-12 — Simulacion de pago**
- Ofrece al menos 2 metodos simulados (tarjeta, efectivo).
- Valida formato de los datos ingresados.
- Muestra confirmacion visual y envia notificacion.
---
 
### Modulo: Trazabilidad de Envios
 
| ID | Actor | Descripcion | Prioridad |
|----|-------|-------------|-----------|
| HU-13 | Cliente | Como cliente, quiero rastrear el estado de mi pedido para saber donde se encuentra mi compra. | Alta |
| HU-14 | Cliente | Como cliente, quiero recibir notificaciones sobre mi pedido para estar informado sin ingresar al sistema. | Media |
 
#### Criterios de aceptacion
 
**HU-13 — Rastrear pedido**
- Linea de tiempo: Pendiente → En preparacion → Enviado → En camino → Entregado.
- Indica fecha y hora de cada cambio de estado.
- Muestra numero de guia simulado.
**HU-14 — Notificaciones de pedido**
- Notificacion al confirmar compra.
- Notificacion al cambiar estado del pedido.
- Notificacion cuando el pedido es despachado.
---
 
### Modulo: Panel Administrativo
 
| ID | Actor | Descripcion | Prioridad |
|----|-------|-------------|-----------|
| HU-15 | Administrador | Como administrador, quiero gestionar el catalogo de productos para mantener la tienda actualizada. | Alta |
| HU-16 | Administrador | Como administrador, quiero gestionar los pedidos del sistema para coordinar el proceso de despacho. | Alta |
| HU-17 | Administrador | Como administrador, quiero ver estadisticas de ventas para tomar decisiones sobre el negocio. | Media |
| HU-18 | Administrador | Como administrador, quiero controlar el stock de productos para evitar vender sin inventario. | Alta |
 
#### Criterios de aceptacion
 
**HU-15 — Gestionar productos**
- Puede crear, editar y eliminar productos.
- Puede subir multiples imagenes por producto.
- Puede activar/desactivar sin eliminar.
**HU-16 — Gestionar pedidos**
- Lista todos los pedidos con filtros por estado y fecha.
- Puede cambiar el estado de cualquier pedido.
- Puede ver el detalle completo de cada pedido.
**HU-17 — Ver estadisticas de ventas**
- Muestra ventas totales del mes.
- Lista productos mas vendidos.
- Grafica de ventas por periodo.
**HU-18 — Controlar stock**
- Actualiza stock manualmente.
- Alerta visual cuando stock < 5 unidades.
- Bloquea la compra si el stock es 0.
---
 
## 2. Requerimientos Funcionales
 
### RF — Usuarios
 
| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-01 | El sistema permite el registro de nuevos usuarios con validacion de datos | Alta |
| RF-02 | El sistema autentica usuarios mediante correo y contrasena | Alta |
| RF-03 | El sistema permite la recuperacion de contrasena via correo electronico | Alta |
| RF-04 | El sistema diferencia roles: Administrador y Cliente | Alta |
| RF-05 | El sistema permite editar el perfil del usuario | Media |
 
### RF — Productos
 
| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-06 | El sistema muestra un catalogo dinamico de productos | Alta |
| RF-07 | El sistema permite filtrar y buscar productos | Alta |
| RF-08 | El sistema muestra el detalle completo de cada producto | Alta |
| RF-09 | El sistema controla el stock en tiempo real | Alta |
| RF-10 | El administrador puede crear, editar y eliminar productos | Alta |
 
### RF — Compras
 
| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-11 | El sistema permite agregar y gestionar un carrito de compras | Alta |
| RF-12 | El sistema calcula automaticamente subtotales y total | Alta |
| RF-13 | El sistema genera un numero de pedido unico por compra | Alta |
| RF-14 | El sistema simula el proceso de pago | Alta |
| RF-15 | El sistema genera confirmacion de compra | Alta |
 
### RF — Envios y Notificaciones
 
| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-16 | El sistema registra y actualiza estados de envio | Alta |
| RF-17 | El sistema asigna un numero de guia simulado a cada pedido | Media |
| RF-18 | El sistema envia notificaciones automaticas por cambios de estado | Media |
 
### RF — Panel Administrativo
 
| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-19 | El panel admin muestra estadisticas basicas de ventas | Media |
| RF-20 | El admin puede actualizar el estado de los pedidos | Alta |
| RF-21 | El sistema restringe el acceso al panel solo a administradores | Alta |
 
---
 
## 3. Requerimientos No Funcionales
 
| ID | Categoria | Requerimiento | Metrica |
|----|-----------|--------------|---------|
| RNF-01 | Rendimiento | Paginas principales cargan en menos de 3 segundos | Conexion 10 Mbps |
| RNF-02 | Rendimiento | Soporta al menos 50 usuarios concurrentes | Prueba de carga basica |
| RNF-03 | Seguridad | Contrasenias almacenadas con hash bcrypt | No texto plano |
| RNF-04 | Seguridad | Comunicacion por HTTPS | Certificado SSL |
| RNF-05 | Seguridad | Proteccion contra SQL Injection y XSS | ORM + sanitizacion |
| RNF-06 | Seguridad | Panel admin protegido por autenticacion y rol | Middleware de autorizacion |
| RNF-07 | Usabilidad | Interfaz intuitiva sin experiencia tecnica | Navegacion sin manual |
| RNF-08 | Usabilidad | Sistema completamente responsivo | Probado en 3 breakpoints |
| RNF-09 | Disponibilidad | Disponibilidad del 95% en entorno academico | Monitoreo basico |
| RNF-10 | Escalabilidad | Arquitectura modular para nuevos modulos | Separacion de capas |
| RNF-11 | Mantenibilidad | Codigo documentado con convenciones del stack | README actualizado |
| RNF-12 | Mantenibilidad | Control de versiones con commits descriptivos | Git con ramas por feature |