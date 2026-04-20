# HU01

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Ver refugio específico |
| **Historia** | Como usuario quiero ver la información específica de un refugio para saber en donde se ubica y cómo contactar al refugio. |
| **Criterios de aceptación** | **Escenario 1. El refugio existe**<br><br>Dado que existen refugios registrados y el refugio específico si es encontrado<br>Cuando el usuario busca el refugio<br>Entonces se muestra la información básica del refugio y se muestra la información de contacto del refugio.<br><br>**Escenario 2. El refugio no se encuentra**<br><br>Dado que existen refugios registrados y el refugio especificado no existe<br>Cuando el usuario intenta buscar el refugio<br>Entonces se mostrará que el refugio no existe.<br><br>**Escenario 3. No hay refugios registrados**<br><br>Dado que no hay refugios registrados<br>Cuando el usuario intenta buscar el refugio<br>Entonces se muestra que no hay refugios registrados. |
| **Mockup** |<img width="700" alt="Buscar Refugio" src="https://github.com/user-attachments/assets/ff9a5c0d-8356-4984-b104-18519192a7ff" />|

---

# HU02

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Añadir mascotas al refugio |
| **Historia** | Como administrador quiero agregar mascotas a un refugio específico para que pueda ser adoptada. |
| **Criterios de aceptación** | **Escenario 1. Se añade una mascota al refugio**<br><br>Dado que existen refugios registrados y se llenan todos los campos de registro<br>Cuando el administrador añade una mascota<br>Entonces la mascota es registrada de manera exitosa.<br><br>**Escenario 2. No hay refugios registrados**<br><br>Dado que no existen refugios registrados<br>Cuando el administrador intenta añadir una mascota<br>Entonces se muestra que no hay refugios registrados y la mascota no es agregada.<br><br>**Escenario 3. Campos faltantes**<br><br>Dado que existen refugios registrados y no se llenan todos los campos de registro<br>Cuando el administrador intenta añadir una mascota<br>Entonces la mascota no es registrada y se indican los datos faltantes.<br><br>**Escenario 4. Formato inválido en los datos**<br><br>Dado que existen refugios registrados y el administrador ingresa datos con formato inválido<br>Cuando el administrador intenta registrar la mascota<br>Entonces el sistema rechaza el registro y muestra un mensaje indicando el error en los datos. |
| **Mockup** |<img width="700" alt="Buscar Refugio (2)" src="https://github.com/user-attachments/assets/9f93f23f-60a5-40dc-8a78-724b4d36092d" />|

---

# HU03

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Editar los datos del refugio |
| **Historia** | Como administrador quiero editar los datos del refugio para actualizar la información. |
| **Criterios de aceptación** | **Escenario 1. Los datos del refugio son actualizados**<br><br>Dado que el refugio específico si es encontrado y se llenan todos los campos para editar y el nombre del refugio es único y el email del refugio es único y el formato del email es correcto<br>Cuando el administrador edita los datos del refugio<br>Entonces se actualiza el refugio con los nuevos datos.<br><br>**Escenario 2. El refugio no se encuentra**<br><br>Dado que el refugio específico no es encontrado<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces se muestra que el refugio no fue encontrado.<br><br>**Escenario 3. Nombre duplicado**<br><br>Dado que el refugio específico si es encontrado y se llenan todos los campos para editar y el nombre del refugio no es único<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces no se actualizan los datos del refugio y se muestra que el nombre está duplicado y se mantienen los datos originales.<br><br>**Escenario 4. Email duplicado**<br><br>Dado que el refugio específico si es encontrado y se llenan todos los campos para editar y el email del refugio no es único<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces no se actualizan los datos del refugio y se muestra que el email está duplicado y se mantienen los datos originales.<br><br>**Escenario 5. Campos faltantes**<br><br>Dado que el refugio específico si es encontrado y no se llenan todos los campos para editar<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces no se actualizan los datos del refugio y se muestran los datos faltantes y se mantienen los datos originales.<br><br>**Escenario 6. Formato inválido**<br><br>Dado que el refugio específico si es encontrado y se llenan todos los campos para editar y el email del refugio es único y el formato del email es incorrecto<br>Cuando el administrador intenta editar los datos del refugio<br>Entonces no se actualizan los datos del refugio y se mantienen los datos originales. |
| **Mockup** |<img width="700" alt="Buscar Refugio (1)" src="https://github.com/user-attachments/assets/bc9b767b-bc3b-452f-bfec-7ecb47303f8b" />|

---

# HU04

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Buscar mascotas con filtros avanzados |
| **Historia** | Como cliente quiero buscar mascotas usando filtros de especie, edad, tamaño, compatibilidad y nivel de actividad para encontrar la que mejor se adapte a mi estilo de vida. |
| **Criterios de aceptación** | 1. El sistema muestra un panel de filtros con opciones de especie, edad, tamaño, espacio requerido (casa/apartamento) y compatibilidad con niños u otras mascotas.<br>2. Al aplicar uno o más filtros, la lista de mascotas se actualiza mostrando solo las que cumplen los criterios seleccionados.<br>3. Si ninguna mascota coincide con los filtros aplicados, el sistema muestra un mensaje indicando que no hay resultados.<br>4. El usuario puede limpiar los filtros y volver a ver todas las mascotas disponibles. |
| **Mockup** | <img width="700" alt="image" src="https://github.com/user-attachments/assets/f943aa84-bcb3-4d01-81ef-ff37a05af124" /> |

---

# HU05

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Enviar mensajes al refugio |
| **Historia** | Como cliente quiero enviar mensajes directamente al refugio desde la plataforma para resolver dudas y coordinar visitas. |
| **Criterios de aceptación** | 1. El usuario puede acceder a un chat o formulario de mensajería desde el perfil de una mascota o desde la página del refugio.<br>2. El mensaje es recibido por el refugio y este puede responder desde su panel.<br>3. El usuario recibe una notificación cuando el refugio responde su mensaje.<br>4. El historial de la conversación queda guardado y visible para ambas partes.<br>5. Si el usuario no está autenticado, el sistema le solicita iniciar sesión antes de enviar un mensaje. |
| **Mockup** | <img width="700" alt="image" src="https://github.com/user-attachments/assets/3e31d5ca-e5ec-4bf7-bdad-dbaf58341354" /> |

---

# HU06

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Actualizar información de la mascota |
| **Historia** | Como adoptante quiero actualizar la dirección y fotos de mi mascota después de la adopción para que el refugio pueda hacer seguimiento a su bienestar. |
| **Criterios de aceptación** | 1. El adoptante puede acceder al perfil de su mascota adoptada desde su cuenta.<br>2. El adoptante puede editar la dirección actual donde vive la mascota.<br>3. El adoptante puede subir nuevas fotografías de la mascota.<br>4. El sistema confirma con un mensaje que la información fue actualizada exitosamente. |
| **Mockup** |<img width="700" alt="image" src="https://github.com/user-attachments/assets/b26acbdd-f14a-469f-8cf9-d4e1a2c7267d" />|

---

# HU07

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Dashboard gestión del refugio |
| **Historia** | Como administrador quiero ver un resumen de adopciones y mascotas para gestionar eficientemente el refugio. |
| **Criterios de aceptación** | 1. El sistema debe presentar un panel principal con métricas clave: total de mascotas en el refugio, solicitudes de adopción en espera y adopciones completadas.<br>2. La interfaz debe incluir un componente visual (gráfica o indicador de progreso) que resuma las actividades de adopción del último semestre.<br>3. El administrador debe poder filtrar la información del dashboard según la especie (Caninos o Felinos) para segmentar el análisis.<br>4. Si un usuario sin rol de administrador intenta acceder a esta URL, el sistema debe redirigirlo a la página principal o mostrar un mensaje de acceso denegado.<br>5. El sistema debe permitir la exportación de un resumen rápido de las estadísticas actuales en formato PDF o vista de impresión. |
| **Mockup** | <img width="700" height="400" alt="HU07" src="https://github.com/user-attachments/assets/80e9d3c3-f30a-41dc-bb0b-355468e43cea" />|

---

# HU08

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Registro de eventos médicos |
| **Historia** | Como administrador quiero registrar vacunas y consultas para que el adoptante conozca el estado de salud de la mascota. |
| **Criterios de aceptación** | 1. El sistema debe proporcionar un formulario específico para ingresar eventos de salud vinculados a una mascota existente.<br>2. Los campos obligatorios para el registro son: Tipo de evento (Vacuna, Desparasitación, Consulta General), Fecha del evento, Nombre del Veterinario y Descripción técnica.<br>3. El historial médico debe visualizarse en una tabla o lista cronológica dentro del perfil detallado de la mascota, accesible para cualquier usuario interesado.<br>4. El sistema debe impedir el registro de eventos médicos con fechas que aún no han ocurrido (fechas futuras).<br>5. Cada registro médico guardado debe generar automáticamente una actualización en el estado "Salud" de la mascota ("Pendiente de vacuna" a "Al día"). |
| **Mockup** |<img width="700" height="400" alt="HU08" src="https://github.com/user-attachments/assets/33cccadd-6a6d-4da9-a2f3-71288a374436" />|

---

# HU09

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Gestión de perfil de usuario |
| **Historia** | Como usuario quiero actualizar mis datos de contacto para que el refugio pueda comunicarse conmigo fácilmente. |
| **Criterios de aceptación** | 1. El usuario debe tener acceso a una vista de "Mi Perfil" donde se carguen sus datos actuales (Nombre, Teléfono, Dirección).<br>2. El sistema debe permitir la edición de la dirección de residencia y el teléfono de contacto para mantener la información actualizada ante el refugio.<br>3. Se debe incluir una opción para cargar o actualizar una imagen de perfil mediante un selector de archivos locales.<br>4. Al intentar guardar cambios, el sistema debe validar que el número de teléfono contenga exactamente 10 dígitos numéricos.<br>5. Si el usuario intenta salir de la edición sin guardar, el sistema debe solicitar una confirmación para no perder los cambios realizados. |
| **Mockup** | <img width="700" height="400" alt="HU09" src="https://github.com/user-attachments/assets/bab044d0-9182-47e1-aaad-a28fbf4948df" />|

---

# HU10

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Iniciar proceso de adopción |
| **Historia** | Como cliente quiero iniciar el proceso de adopción de una mascota para poder adoptarla. |
| **Criterios de aceptación** | **Escenario 1: Solicitud de adopción exitosa**<br><br>Dado que el usuario está autenticado y existe una mascota disponible para adopción<br>Cuando el usuario selecciona la mascota e inicia el proceso de adopción<br>Entonces el sistema registra la solicitud de adopción correctamente.<br><br>**Escenario 2: Usuario no autenticado**<br><br>Dado que el usuario no ha iniciado sesión<br>Cuando intenta iniciar un proceso de adopción<br>Entonces el sistema solicita autenticarse antes de continuar.<br><br>**Escenario 3: Mascota no disponible**<br><br>Dado que la mascota ya no se encuentra disponible (estado diferente de AVAILABLE)<br>Cuando el usuario intenta iniciar la adopción<br>Entonces el sistema muestra un mensaje indicando que la mascota no está disponible.<br><br>**Escenario 4: Error en el registro**<br><br>Dado que ocurre un error en el sistema al registrar la adopción<br>Cuando el usuario intenta iniciar el proceso<br>Entonces el sistema informa que la solicitud no pudo ser registrada. |
| **Mockup** | <img width="700" height="400" alt="Mesa de trabajo 2-80" src="https://github.com/user-attachments/assets/120e9d04-2331-4aa5-8c37-ffd3eeacc617" />|

---

# HU11

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Gestionar estado de adopción |
| **Historia** | Como administrador quiero gestionar el estado de una adopción para controlar su progreso. |
| **Criterios de aceptación** | **Escenario 1: Cambio de estado exitoso**<br><br>Dado que existe una adopción registrada y el administrador tiene permisos válidos<br>Cuando el administrador actualiza el estado de la adopción<br>Entonces el sistema guarda el nuevo estado correctamente.<br><br>**Escenario 2: Adopción no encontrada**<br><br>Dado que la adopción no existe en el sistema<br>Cuando el administrador intenta gestionarla<br>Entonces el sistema muestra un mensaje indicando que la adopción no fue encontrada.<br><br>**Escenario 3: Estado inválido**<br><br>Dado que existe una adopción registrada<br>Cuando el administrador intenta asignar un estado no válido<br>Entonces el sistema rechaza la operación y muestra un mensaje de error.<br><br>**Escenario 4: Usuario sin permisos**<br><br>Dado que el usuario no tiene rol de administrador<br>Cuando intenta gestionar el estado de una adopción<br>Entonces el sistema deniega el acceso y muestra un mensaje de permisos insuficientes.<br><br>**Escenario 5: Persistencia del estado**<br><br>Dado que el estado de la adopción fue actualizado<br>Cuando se consulta nuevamente la adopción<br>Entonces el sistema muestra el estado actualizado correctamente. |
| **Mockup** |<img width="700" height="400" alt="Mesa de trabajo 6-80" src="https://github.com/user-attachments/assets/80b817b0-ef06-4c23-bdda-35a104d3f040" /> |

---

# HU12

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Registrar devolución de mascota |
| **Historia** | Como administrador quiero gestionar el estado de una adopción para controlar su progreso. |
| **Criterios de aceptación** | **Escenario 1: Devolución registrada exitosamente**<br><br>Dado que existe una adopción activa o en curso y el administrador tiene permisos válidos<br>Cuando el administrador registra la devolución de la mascota<br>Entonces el sistema guarda la devolución correctamente y actualiza el estado de la mascota a "RETURNED".<br><br>**Escenario 2: Adopción no encontrada**<br><br>Dado que no existe una adopción asociada a la mascota<br>Cuando el administrador intenta registrar la devolución<br>Entonces el sistema muestra un mensaje indicando que la adopción no fue encontrada.<br><br>**Escenario 3: Datos incompletos**<br><br>Dado que el administrador no diligencia todos los campos requeridos (motivo, fecha)<br>Cuando intenta registrar la devolución<br>Entonces el sistema rechaza el registro e indica los datos faltantes.<br><br>**Escenario 4: Usuario sin permisos**<br><br>Dado que el usuario no tiene rol de administrador<br>Cuando intenta registrar una devolución<br>Entonces el sistema deniega la acción y muestra un mensaje de permisos insuficientes.<br><br>**Escenario 5: Fecha inválida**<br><br>Dado que el administrador ingresa una fecha de devolución futura<br>Cuando intenta registrar la devolución<br>Entonces el sistema rechaza el registro y muestra un mensaje de error. |
| **Mockup** |<img width="700" height="400" alt="Mesa de trabajo 6_1-80" src="https://github.com/user-attachments/assets/73496e96-d22c-47c2-8d8a-2373d8466654" />|

---

# HU13
### estos son mockups que se lanzaran postereormente ...(extras)

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Consultar historial de adopciones |
| **Historia** | Como usuario quiero consultar el historial de adopciones para conocer las adopciones realizadas. |
| **Criterios de aceptación** | **Escenario 1: Consulta exitosa del historial**<br><br>Dado que existen adopciones registradas en el sistema<br>Cuando el usuario accede a su historial de adopciones<br>Entonces el sistema muestra la lista de adopciones asociadas al usuario.<br><br>**Escenario 2: Sin historial de adopciones**<br><br>Dado que el usuario no tiene adopciones registradas<br>Cuando intenta consultar su historial<br>Entonces el sistema muestra un mensaje indicando que no tiene adopciones.<br><br>**Escenario 3: Visualización de detalles**<br><br>Dado que existen adopciones en el historial<br>Cuando el usuario selecciona una adopción específica<br>Entonces el sistema muestra los detalles (mascota, fechas, estado).<br><br>**Escenario 4: Usuario no autenticado**<br><br>Dado que el usuario no ha iniciado sesión<br>Cuando intenta acceder al historial de adopciones<br>Entonces el sistema solicita autenticación.<br><br>**Escenario 5: Error en la consulta**<br><br>Dado que ocurre un error en el sistema<br>Cuando el usuario intenta consultar el historial<br>Entonces el sistema muestra un mensaje de error. |
| **Mockup** | imagen |

---

# HU14

| Elemento | Descripción |
|----------|-------------|
| **Nombre** | Registrar seguimiento de adopción |
| **Historia** | Como administrador quiero registrar seguimientos de adopción para monitorear el estado de la mascota. |
| **Criterios de aceptación** | **Escenario 1: Seguimiento registrado exitosamente**<br><br>Dado que existe una adopción registrada y el administrador tiene permisos válidos<br>Cuando el administrador registra un seguimiento de la adopción<br>Entonces el sistema guarda la información correctamente.<br><br>**Escenario 2: Adopción no encontrada**<br><br>Dado que la adopción no existe en el sistema<br>Cuando el administrador intenta registrar el seguimiento<br>Entonces el sistema muestra un mensaje indicando que la adopción no fue encontrada.<br><br>**Escenario 3: Datos incompletos**<br><br>Dado que el administrador no diligencia todos los campos requeridos (fecha, descripción)<br>Cuando intenta registrar el seguimiento<br>Entonces el sistema rechaza el registro e indica los datos faltantes.<br><br>**Escenario 4: Usuario sin permisos**<br><br>Dado que el usuario no tiene rol de administrador<br>Cuando intenta registrar un seguimiento<br>Entonces el sistema deniega la acción y muestra un mensaje de permisos insuficientes.<br><br>**Escenario 5: Consulta de seguimientos**<br><br>Dado que existen seguimientos registrados<br>Cuando se accede al detalle de una adopción<br>Entonces el sistema muestra el historial de seguimientos realizados. |
| **Mockup** | imagen |