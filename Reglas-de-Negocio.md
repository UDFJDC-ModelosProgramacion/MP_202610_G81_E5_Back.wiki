## Error en la Relación JPA

| Entity/Association| Metodo | Regla | Responsable|
|--------|--------|--------|--------|
|  Adopter| Create |  | Santiago Rincon |
|  Adopter| Update |  | Santiago Rincon |
|  Adopter| Delete|  | Santiago Rincon|
| AdoptionRequest | Create | Adopter no debe tener otro request pendiente y la id de la mascota debe ser valida (que esté libre o exista) | Dylan Silva  |
| AdoptionRequest | Update | AdoptionProcess aún no habrá empezado o hace falta información de Adopter  | Dylan Silva  |
| AdoptionRequest | Delete | AdoptionProcess debe terminar su ciclo de vida | Dylan Silva  |
| AdoptionProcess | Create | El status de AdoptionRequest debe estar aprobado y un veterinario debe estar libre | Dylan Silva |
| AdoptionProcess | Update | Veterinario aprueba/rechaza la petición | Dylan Silva  |
| AdoptionProcess | Delete | El status del proceso debe estar cerrado/aprobado y sin uso en otras clases | Dylan Silva  |
| Event | Create | Los atributos no deben ser nulo | Daniel Martinez |
| Event | Update | No se puede actualizar un evento si está en curso | Daniel Martinez |
| Event | Delete |No se puede eliminar un evento en curso| Daniel Martinez |
| LifeEvent | Create | Los atributos no deben ser nulos| Daniel Cruz |
| LifeEvent | Create | La mascota asociada debe existir| Daniel Cruz |
| LifeEvent | Update | El tipo de evento debe seguir existiendo en el la clase TypeLE| Daniel Cruz |
| LifeEvent | Delete | No se puede borrar si es el primer LifeEvent de la mascota | Daniel Cruz |
| MedicalRecord | Create | Los atributos no deben ser nulos | Daniel Martinez |
| MedicalRecord | Update |  |Daniel Martinez |
| MedicalRecord | Delete | No se puede eliminar si existen mascotas asociadas a él |Daniel Martinez |
| Pet | Create | El nombre de la mascota no puede ser nulo | Daniel Cruz |
| Pet | Create | La edad debe ser mayor o igual a 0 | Daniel Cruz |
| Pet | Update | El refugio de la mascota debe existir y el adoptante de ser el caso | Daniel Cruz |
| Pet | Update | La mascota debe pertemecer a un refugio o a un adoptante| Daniel Cruz |
| Pet | Delete | No se puede borrar una mascota que tenga un AdoptionProcess o AdoptionRequest activos | Daniel Cruz |
| Shelter | Create |  | Daniel Martinez |
| Shelter | Update |  | Daniel Martinez |
| Shelter | Delete | No se puede eliminar un refugio con procesos activos  | Daniel Martinez |
| TrialCohabitation | Create | AdoptionRequest habrá sido aprobada | Dylan Silva  |
| TrialCohabitation | Update | El adoptante decide acabar el periodo de cohabitación antes de tiempo | Dylan Silva   |
| TrialCohabitation | Delete | Status debe aparecer como terminado | Dylan Silva  |
| TypeLE | Create | El nombre del tipo de evento debe ser único |Daniel Cruz  |
| TypeLE | Update | El nombre debe seguir siendo único |Daniel Cruz  |
| TypeLE | Delete | No se puede eliminar si existen LifeEvent asociados al tipo |Daniel Cruz  |
| Veterinarian | Create |  | Santiago Rincon |
| Veterinarian | Update |  | Santiago Rincon |
| Veterinarian | Delete |  | Santiago Rincon |
| MedicalRecord to Veterinarian| Create| | Santiago Rincon |
| MedicalRecord to Veterinarian| Update|  | Santiago Rincon |
| MedicalRecord to Veterinarian| Delete |  | Santiago Rincon |