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
| Event | Create |  | Daniel Martinez |
| Event | Update |  | Daniel Martinez |
| Event | Delete |  | Daniel Martinez |
| LifeEvent | Create |  | Daniel Cruz |
| LifeEvent | Update |  | Daniel Cruz |
| LifeEvent | Delete |  | Daniel Cruz |
| MedicalRecord | Create |  | Daniel Martinez |
| MedicalRecord | Update |  |Daniel Martinez |
| MedicalRecord | Delete |  |Daniel Martinez |
| Pet | Create |  | Daniel Cruz |
| Pet | Update |  | Daniel Cruz |
| Pet | Delete |  | Daniel Cruz |
| Shelter | Create |  | Daniel Martinez |
| Shelter | Update |  | Daniel Martinez |
| Shelter | Delete |  | Daniel Martinez |
| TrialCohabitation | Create | AdoptionRequest habrá sido aprobada | Dylan Silva  |
| TrialCohabitation | Update | El adoptante decide acabar el periodo de cohabitación antes de tiempo | Dylan Silva   |
| TrialCohabitation | Delete | Status debe aparecer como terminado | Dylan Silva  |
| TypeLE | Create |  |Daniel Cruz  |
| TypeLE | Update |  |Daniel Cruz  |
| TypeLE | Delete |  |Daniel Cruz  |
| Veterinarian | Create |  | Santiago Rincon |
| Veterinarian | Update |  | Santiago Rincon |
| Veterinarian | Delete |  | Santiago Rincon |
| MedicalRecord to Veterinarian| Create|  | Santiago Rincon |
| MedicalRecord to Veterinarian| Update|  | Santiago Rincon |
| MedicalRecord to Veterinarian| Delete |  | Santiago Rincon |