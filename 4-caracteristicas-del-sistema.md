## 4.1 Documentación de historias

|Código|Título|Descripción|
|------|------|-----------|
|[HU1.01](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/1)|Gestion de roles de usuario |La historia permite al administrador gestionar los roles de usuario para asignar los permisos adecuados a cada uno mediante un menú desplegable y un botón de inicio de sesión. Solo el Administrador puede modificar los roles.|
|[HU2.02](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/2)|Panel de administración |Esta historia permite al Administrador gestionar usuarios, menús, reportes y configuraciones del sistema, manteniendo el control total de la operación. Incluye creación y edición de datos, validaciones, confirmaciones y acceso exclusivo para administradores.|
|[HU3.03](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/3)|Registro y consulta de medidas por mesero |Esta historia permite al Mesero registrar y consultar pedidos presenciales, mostrando su estado en tiempo real mediante etiquetas de color. Facilita la atención en mesa, el seguimiento de pedidos y restringe la edición solo al mesero que los creó.|
|[HU4.04](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/4)|Visualizacion y actualización de pedidos por cocinero |Esta historia permite al Cocinero visualizar los pedidos pendientes y actualizar su estado a “Listo”, mostrando alertas y tiempos de preparación. Facilita una gestión ordenada de la cocina y mantiene informados al mesero o repartidor.|
|[HU5.05](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/5)|Consulta y entrega de pedidos por repartidor |Esta historia permite al Repartidor consultar sus pedidos asignados, actualizar su estado y registrar incidencias, manteniendo un control claro y actualizado de las entregas hasta su finalización.|
|[HU6.06](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/6)|Registro y consulta de pedidos | Esta historia permite al Cliente registrarse, iniciar sesión y consultar su historial de pedidos, además de calificar productos y recibir notificaciones de estado. Garantiza una experiencia segura, personalizada y con control total sobre sus compras.|
|[HU7.07](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/7)|Registro de información completa del pedido| Esta historia permite al Sistema registrar y gestionar toda la información de los pedidos, garantizando su trazabilidad y control. Incluye validaciones, cálculos automáticos, generación de ID únicos y exportación de datos en formato CSV.|
|[HU8.08](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/8)|Pagos en línea y en efectivo |Esta historia permite al Cliente realizar el pago en línea de su pedido con distintos métodos, garantizando validación segura, confirmación automática y trazabilidad de cada transacción en los reportes del sistema.|
|[HU9.09](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/9)|Pedidos desde web o aplicación móvil |Esta historia permite al Cliente hacer pedidos en línea desde la web o la app, buscando y seleccionando productos fácilmente, con actualización automática del total y confirmación rápida de la compra.|
|[HU10.10](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/10)|Modificacion y calificación de pedidos |Esta historia permite al Cliente modificar o cancelar un pedido pendiente, actualizando productos, cantidades o dirección antes de su confirmación, con notificaciones automáticas y una interfaz adaptable a web y móvil.|
|[HU11.11](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/11)|Gestion dinámica del menú| Esta historia permite al Administrador del restaurante agregar, editar o eliminar platos del menú, asegurando que la carta esté siempre actualizada y visible para los clientes, con validaciones, vista previa y confirmaciones automáticas.|
|[HU12.12](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/12)|Actualizacion automática del inventario |Esta historia permite al Sistema actualizar automáticamente el inventario según los pedidos, manteniendo el control del stock y registrando los movimientos en un historial con fecha, hora y motivo de ajuste.|
|[HU13.13](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/13)|Manejo de estados del pedido| Esta historia permite al Sistema gestionar y mostrar los estados de los pedidos en tiempo real, asegurando una transición válida entre ellos, registro de cambios y una visualización clara del progreso con etiquetas de color.|
|[HU14.14](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/14)|Generacion de reportes| Esta historia permite al Administrador generar reportes de ventas y pedidos con filtros por fecha, datos clave del negocio y opciones de exportar a Excel o PDF, facilitando el análisis y la toma de decisiones.|
|[HU15.15](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/15)|Notificaciones |Esta historia permite al Cliente recibir notificaciones sobre el estado de sus pedidos, ya sea por correo o dentro del sistema, con un historial visible y configurable para mantenerse informado en tiempo real.|
|[HU16.16](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/16) |Notificaciones |El cliente necesita recibir una notificación inmediata cuando su pedido pase al estado “Listo”, incluso si la app está cerrada. La notificación debe mostrar la información clave del pedido y permitir abrir el seguimiento con un toque. El sistema debe garantizar que solo se envíe una notificación por pedido, registrarla internamente, mostrar un aviso dentro de la app si el usuario tiene las notificaciones apagadas y actualizar el tiempo estimado si cambia.|


##  Actores Principales y sus Historias de Usuario

El sistema de gestión de pedidos identifica cinco actores principales que interactúan directamente con funcionalidades específicas: **Administrador**, **Mesero**, **Cocinero**, **Repartidor** y **Cliente**. También se incluyen las **Funcionalidades del Sistema** (transversales).

---

### 4.2 Funciones del administrador (Admin)

El Administrador tiene el control total del sistema, enfocándose en la gestión de usuarios, configuración y reportes.

| Código | Título |Descripción|
| --- | --- | --- |
|[HU1.01](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/1)| Gestión de roles de usuario | Modificar roles y asignar permisos a los usuarios. |
|[HU2.02](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/2)| Panel de administración | Gestionar usuarios, menús, reportes y configuraciones del sistema. |
|[HU11.11](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/11)| Gestión dinámica del menú | Agregar, editar o eliminar platos del menú. |
|[HU14.14](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/14)| Generación de reportes | Generar reportes de ventas y pedidos con filtros y exportación. |

---

### 4.3 Funciones del mesero 

El Mesero se enfoca en la gestión y registro de pedidos presenciales en las mesas.

| Código | Título |Descripción|
| --- | --- | --- |
|[HU3.03](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/3)| Registro y consulta de medidas por mesero | Registrar y consultar pedidos presenciales, y ver su estado en tiempo real. |

---

### 4.4 Funciones del cocinero

El Cocinero se enfoca en la visualización, preparación y actualización del estado de los pedidos.

| Código | Título |Descripción|
| --- | --- | --- |
|[HU4.04](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/4)| Visualización y actualización de pedidos por cocinero | Ver pedidos pendientes y actualizar su estado a “Listo”. |

---

### 4.5 Funciones del repartidor

El Repartidor se enfoca en la consulta, entrega física y actualización del estado de los pedidos a domicilio.

| Código | Título |Descripción|
| --- | --- | --- |
|[HU5.05](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/5)| Consulta y entrega de pedidos por repartidor | Consultar pedidos asignados y actualizar su estado hasta su finalización. |

---

### 4.5 Funciones del cliente

El Cliente interactúa con la plataforma para buscar, ordenar, pagar, calificar y dar seguimiento a sus compras.

| Código | Título |Descripción|
| --- | --- | --- |
|[HU6.06](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/6)| Registro y consulta de pedidos | Registrarse, iniciar sesión y consultar su historial de pedidos. |
|[HU8.08](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/8)| Pagos en línea y en efectivo | Realizar el pago en línea o seleccionar la opción de pago en efectivo. |
|[HU9.09](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/9)| Pedidos desde web o aplicación móvil | Hacer pedidos en línea (buscar y seleccionar productos). |
|[HU10.10](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/10)|Modificación y calificación de pedidos | Modificar, cancelar un pedido pendiente o calificar productos. |
|[HU15.15](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/15)| Notificaciones | Recibir notificaciones sobre el estado de sus pedidos (correo o app). |
|[HU16.16](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/16) |Notificaciones |El cliente necesita recibir una notificación inmediata cuando su pedido pase al estado “Listo”.|
---

### 4.6 Funciones del sistema (Funcionalidades Transversales)

Estas historias describen funciones internas cruciales para la operación y trazabilidad que se ejecutan automáticamente por el sistema.

| Código | Título |Descripción|
| --- | --- | --- |
|[HU7.07](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/7)| Registro de información completa del pedido | Registrar, calcular y gestionar toda la información de los pedidos (ID, trazabilidad). |
|[HU12.12](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/12)| Actualización automática del inventario | Actualizar el stock automáticamente según los pedidos registrados. |
|[HU13.13](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1Andresayala21/issues/13)| Manejo de estados del pedido | Gestionar las transiciones válidas y la visualización en tiempo real de los estados de un pedido. |