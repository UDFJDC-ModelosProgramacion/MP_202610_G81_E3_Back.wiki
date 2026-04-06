
# Diagrama UML - Strategy

## Versión actualizada

![diagrama actual](https://github.com/user-attachments/assets/e7e0666f-9f70-49ab-8d86-130d8fa9c10a)


# Diagrama UML - Strategy

![Diagrama Strategy UML](https://github.com/user-attachments/assets/7044d3b8-52e9-43dc-aacd-f98f420f0a98)

# Justificación de las mejoras

Se implentó el patrón strategy en dos secciones del diagrama para la mejora de aspectos importantes.
### Adoptar

Para este segmento se creó una interfaz, para realizar múltiples procesos para los cambios en la adopción, con el fin de seguir los diferentes procesos de adopción.

En este caso se separaron en dos.

`Adopción definitiva` : cuando se realiza una adopción definitiva para iniciar la formalización de la adopción.

`Tiempo de Prueba` : cuando la persona está realizando un tiempo de prueba para la adopción.

### Eventos médicos

En este caso se realizó una separación para diferenciar los procesos que se deben realizar para cada proceso médico, puesto que estos no son los mismos en cada uno de los eventos de las mascotas.

En este se establecieron **3** principales eventos, cada uno con tratamientos diferentes compartiendo la interfaz de tratamiento de evento médico.

- `Accidente`
- `Cirugía`
- `Enfermedad`

# Importancia del patrón Strategy

Gracias a este patrón se pudieron hacer mejoras significativas para el sistema, además de que con el uso de este patrón podemos cambiar los comportamientos establecidos en el momento de ejecución.

# Posibles mejoras

En este caso se aplicó el patrón que implementa interfaces que permiten cambiar comportamientos, lo cual resulta útil para el desarrollo del proyecto.
Adicionalmente se deja en claro que el diagrama puede seguir mejorando para que el código sea lo mas óptimo posible, facilitando así su comprensión y usando herramientas que son útiles como los modelos de programación.


# Diagrama Grupal UML 

![Diagrama UML Final](https://github.com/user-attachments/assets/2ada59e3-b24d-4106-a08d-d630a6bd3545)


# Justificacion del diagrama

## 1. Propósito de clases

Para el proyecto se consideraron las siguientes clases, que permiten organizar la información, así como establecer relaciones.

 - **Refugio:** Esta clase cuenta con un equipo de veterinarios, un  grupo de mascotas y datos relacionados con la ubicación del refugio.

 - **Mascota:** Permite almacenar los datos de cada mascota del refugio, con las especificaciones considerables para la adopción.

 - **Veterinario:** Clase que cuenta con datos del veterinario que es parte del equipo médico de un refugio, este realiza un seguimiento del proceso de adopción de mascotas.

 - **Cliente:** Representa los datos de un posible adoptante.

 - **Adoptante:** Es una clase hija de cliente el cual posee datos adicionales correspondientes con la adopción, permitiendo ver si la persona es o no apta para la mascota.

 - **RegistroVacunacion:** Cuenta con los datos de vacunación de una mascota, además de que da un seguimiento para próximos controles de vacunas.

 - **EventoMedico:** Cuenta con los datos de un posible evento médico que se haya podido generar a una mascota.

 - **Adopción:** Este relaciona al adoptante con la mascota, especificando si el proceso fue o no exitoso.

 - **Devolución:** Este registra la devolución de una mascota al refugio después de un intento fallido de adopción después del tiempo de prueba del adoptante.

 - **EventoRefugio:** Este representa un evento realizado por el refugio, este puede ser de tipo TipoEventoRefugio.

 - **Mensaje:** Representa el contenido y datos de envío de un mensaje.

 - **Calendario:** Relaciona los eventos del refugio para tener un control de las nuevas actividades que se realizan en el refugio.Cada refugio posee su propio calendario de eventos.

 - **SeguimientoAdopcion:** Permite que los veterinarios tengan un seguimiento a las mascotas asignadas.

 - **Notificación:** Genera un mensaje para informar de los eventos organizados por el refugio.

## 2. Enumeradores:
Permiten dar opciones específicas en los datos, entre las que se consideraron para el diagrama se encuentran:

- LlegadaRefugio: NacidoRefugio, Rescatado.
- TipoEventoMedico: Accidente, Cirugía, Enfermedad.
- TipoVivienda: Apartamento, Casa.
- EstadoMascota: Disponible, Adoptado, EnPrueba, Devuelto.
- TipoEventoRefugio: Feria, Campaña, Taller.

## 3. Gestores: 

- **GestorMascota:** Permite crear nuevos perfiles de mascotas, así como buscar por características específicas según las necesidades
- **GestorAdopcion:** Lleva un control de la adopción de la mascota, en donde se actualizan los tiempos de prueba y devolución.
- **GestorMensaje:* Crea un canal de comunicación entre los clientes y el refugio, para solucionar dudas.
- **GestorRefugio:** Gestiona los datos de las mascotas, así como la gestión de las solicitudes de adopción y el registro/eliminación de refugios.

## 4. Relaciones (Asociaciones)

| Relación | Tipo | Justificación |
|---|---|---|
| Mascota — RegistroVacuna | Composición (1:*) | El registro de vacunas pertenece únicamente a la mascota. Si la mascota se elimina, su historial desaparece. |
| Mascota — EventoMedico | Composición (1:*) | Los eventos médicos forman parte del expediente clínico del animal. |
| Mascota — SeguimientoDeAdopcion | Asociación (1:*) | Permite registrar controles posteriores a la adopción. |
| Mascota — Adopcion | Asociación (1:*) | Mantiene historial de procesos de adopción de la mascota. |
| Mascota — EstadoMascota | Asociación (enum) | Define el estado operativo de la mascota. |
| Mascota — LlegadaRefugio | Asociación (enum) | Indica el origen de ingreso del animal. |
| Cliente — Adoptante | Herencia | Adoptante es un tipo especializado de Cliente. |
| Cliente — Veterinario | Herencia | Veterinario es un tipo especializado de Cliente. |
| Adoptante — Adopcion | Asociación (1:*) | Un adoptante puede realizar múltiples adopciones. |
| Adopcion — Mascota | Asociación (*:1) | Cada adopción corresponde a una mascota específica. |
| Adopcion — Refugio | Asociación (*:1) | La adopción es gestionada por un refugio. |
| Adoptante — TipoVivienda | Asociación (enum) | Permite validar requisitos según tipo de vivienda. |
| Adopcion — Devolucion | Asociación (1:0..1) | Una adopción puede terminar en devolución. |
| Veterinario — SeguimientoDeAdopcion | Asociación (1:*) | Un veterinario puede tener varios seguimientos asignados. |
| Refugio — Mascota | Agregación (1:*) | El refugio administra mascotas. |
| Refugio — EventoRefugio | Composición (1:*) | Los eventos dependen del refugio. |
| EventoRefugio — TipoEventoRefugio | Asociación (enum) | Clasifica el tipo de evento. |
| Calendario — EventoRefugio | Agregación (1:*) | El calendario contiene eventos programados. |
| Refugio — Calendario | Composición (1:1) | El calendario pertenece al refugio. |
| Mensaje — Cliente | Asociación (*:1) | Un cliente puede generar múltiples mensajes. |
| Notificacion — Refugio | Asociación (*:1) | Las notificaciones se generan en el refugio. |
| GestorMascota — Mascota | Dependencia | Clase de control para operaciones de mascota. |
| GestorAdopcion — Adopcion | Dependencia | Gestiona procesos de adopción. |
| GestorMensaje — Mensaje | Dependencia | Gestiona creación de mensajes. |
| GestorRefugio — Refugio | Dependencia | Administra operaciones del refugio. |

## 5. Preguntas del Cliente:

1. Transferencias: ¿Pueden haber transferencias de veterinarios entre procesos de tratamiento de mascotas?

2. Adopción: ¿El adoptante puede adoptar más de una mascota?

3. Contacto: ¿Un adoptante puede contactar a múltiples refugios? 

4. Visibilidad de Eventos: ¿Los EventoRefugio son privados para el personal o son públicos para que cualquier Cliente pueda inscribirse desde la web?

5. Gestión de Vacunas: En el SeguimientoDeAdopcion, ¿el método actualizarVacuna debe crear automáticamente un nuevo registro en la clase RegistroVacunacion o son datos separados?

6. Alertas Automáticas: ¿El sistema debe generar una Notificacion automática cuando se cumpla la fechaProximaDosis en el registro de vacunas?

7. Historial de Salud: ¿Un veterinario externo al refugio puede registrar un EventoMedico si el adoptante lleva a la mascota a una clínica privada durante el periodo de prueba?

8. Eliminación de Datos: En los "Gestores" de la capa de control, ¿el método eliminarMascota borra el registro físicamente o solo cambia su estado a "Inactivo" para conservar las estadísticas?
