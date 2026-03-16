### Entidad: Shelter
| Método | Regla | Responsable |
| :--- | :--- | :--- |
| Create/Update | Todos los datos deben ser diligenciados. El formato de los correos debe ser válido. Los nombres y correos no pueden repetirse. | Angie Xiomara Fuentes Montañez |
| Delete | No deben existir eventos próximos. No se puede eliminar si hay mascotas asignadas. | Angie Xiomara Fuentes Montañez |

### Entidad: ShelterEvent
| Método | Regla | Responsable |
| :--- | :--- | :--- |
| Create | Llenar todos los campos. No pueden haber eventos con fechas repetidas. | Angie Xiomara Fuentes Montañez |
| Update | No pueden haber eventos con fechas repetidas. | Angie Xiomara Fuentes Montañez |
| Delete | Se puede borrar cualquier evento. | Angie Xiomara Fuentes Montañez |

### Entidad: Message
| Método | Regla | Responsable |
| :--- | :--- | :--- |
| Create | Para enviar mensajes deben llenar todos los campos. | Angie Xiomara Fuentes Montañez |
| Delete | Se debe borrar todo el mensaje. | Angie Xiomara Fuentes Montañez |

### Entidad: Pet
| Método | Regla | Responsable |
| :--- | :--- | :--- |
| Create | Todos los campos obligatorios deben diligenciarse. Debe existir al menos una foto. Debe asociarse al shelter. | David Mauricio Pardo Jiménez |
| Update | Solo se pueden editar datos básicos (descripción, fotos, temperamento). El estado de adopción lo gestiona el sistema. | David Mauricio Pardo Jiménez |

### Entidad: VaccinationRecord
| Método | Regla | Responsable |
| :--- | :--- | :--- |
| Create | Todos los campos deben diligenciarse. No repetir vacuna en misma fecha para la misma mascota. Solo veterinarios del shelter. | David Mauricio Pardo Jiménez |
| Delete | Solo para corregir un error. Para cambiar fecha se debe eliminar y crear uno nuevo. | David Mauricio Pardo Jiménez |

### Entidad: MedicalEvent
| Método | Regla | Responsable |
| :--- | :--- | :--- |
| Create | Todos los campos obligatorios. No se permiten eventos duplicados. El primer evento debe describir cómo llegó la mascota. | David Mauricio Pardo Jiménez |
| Delete | No se permite eliminar. Para corregir fecha se debe eliminar y crear uno nuevo. | David Mauricio Pardo Jiménez |