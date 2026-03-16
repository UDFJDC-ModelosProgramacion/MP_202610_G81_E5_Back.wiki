## Error en la Relación JPA

| Entity/Association| Metodo | Regla | Responsable|
|--------|--------|--------|--------|
|  Adopter| Create | Adopter debe tener un documento de identificación único en el sistema. | Santiago Rincon |
|  Adopter| Update | El documento de identificación de adopter no puede modificarse una vez registrado.  | Santiago Rincon |
|  Adopter| Delete| No se puede eliminar un adopter si tiene solicitudes de adopción registradas.  | Santiago Rincon|
| AdoptionRequest | Create | Adopter no debe tener otro request pendiente | Dylan Silva  |
| AdoptionRequest | Create | La id de la mascota debe ser valida (que esté libre o exista) | Dylan Silva  |
| AdoptionRequest | Update | AdoptionProcess aún no habrá empezado o hace falta información de Adopter  | Dylan Silva  |
| AdoptionRequest | Delete | AdoptionProcess debe terminar su ciclo de vida | Dylan Silva  |
| AdoptionProcess | Create | El status de AdoptionRequest debe estar aprobado | Dylan Silva |
| AdoptionProcess | Create | Debe existir un veterinario libre | Dylan Silva |
| AdoptionProcess | Update | Veterinario aprueba o rechaza la petición | Dylan Silva  |
| AdoptionProcess | Delete | El status del AdoptionProcess debe estar cerrado/aprobado  | Dylan Silva  |
| AdoptionProcess | Delete | El status de TrialCohabitation debe estar cerrado/aprobado  | Dylan Silva  |
| Event | Create | Los atributos no deben ser nulo | Daniel Martinez |
| Event | Update | No se puede actualizar un evento si está en curso | Daniel Martinez |
| Event | Delete |No se puede eliminar un evento en curso| Daniel Martinez |
| LifeEvent | Create | Los atributos no deben ser nulos| Daniel Cruz |
| LifeEvent | Create | La mascota asociada debe existir| Daniel Cruz |
| LifeEvent | Update | El tipo de evento debe seguir existiendo en el la clase TypeLE| Daniel Cruz |
| LifeEvent | Delete | No se puede borrar si es el primer LifeEvent de la mascota | Daniel Cruz |
| MedicalRecord | Create | Los atributos no deben ser nulos | Daniel Martinez |
| MedicalRecord | Update | No se puede modificar la mascota asociada al historial médico. |Daniel Martinez |
| MedicalRecord | Delete | No se puede eliminar si existen mascotas asociadas a él |Daniel Martinez |
| Pet | Create | El nombre de la mascota no puede ser nulo | Daniel Cruz |
| Pet | Create | La edad debe ser mayor o igual a 0 | Daniel Cruz |
| Pet | Update | El refugio de la mascota debe existir y el adoptante de ser el caso | Daniel Cruz |
| Pet | Update | La mascota debe pertemecer a un refugio o a un adoptante| Daniel Cruz |
| Pet | Delete | No se puede borrar una mascota que tenga un AdoptionProcess| Daniel Cruz |
| Shelter | Create | Los atributos no deben ser nulos y el nombre debe ser único | Daniel Martinez |
| Shelter | Update | No se puede modificar la ubicación (dirección) si el refugio tiene mascotas asignadas | Daniel Martinez |
| Shelter | Delete | No se puede eliminar un refugio con procesos activos  | Daniel Martinez |
| TrialCohabitation | Create | AdoptionProcess habrá sido aprobada | Dylan Silva  |
| TrialCohabitation | Update | La fecha final nueva debe ser diferente a la fecha final antigua | Dylan Silva   |
| TrialCohabitation | Delete | Status debe aparecer como terminado | Dylan Silva  |
| TypeLE | Create | El nombre del tipo de evento debe ser único |Daniel Cruz  |
| TypeLE | Update | El nombre debe seguir siendo único |Daniel Cruz  |
| TypeLE | Delete | No se puede eliminar si existen LifeEvent asociados al tipo |Daniel Cruz  |
| Veterinarian | Create | El veterinario debe tener un número de licencia profesional único | Santiago Rincon |
| Veterinarian | Update | No se puede actualizar un veterinario si está asignado a un proceso de adopción activo | Santiago Rincon |
| Veterinarian | Delete | No se puede eliminar un veterinario si tiene historiales médicos asociados | Santiago Rincon |
| MedicalRecord to Veterinarian| Create| Debe existir una mascota registrada y un veterinario válido para crear el historial médico | Santiago Rincon |
| MedicalRecord to Veterinarian| Update| Solo se pueden modificar diagnóstico y tratamiento, no la mascota ni el veterinario asociado | Santiago Rincon |
| MedicalRecord to Veterinarian| Delete | No se puede eliminar un historial médico si está asociado a un proceso de adopción activo | Santiago Rincon |