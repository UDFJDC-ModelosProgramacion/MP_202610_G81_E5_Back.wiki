## Implementación del Patrón Observer

<img width="1329" height="582" alt="Copia de Diagram Pets drawio (2)" src="https://github.com/user-attachments/assets/e2bccb65-1e0d-492b-90e9-f5794a1f0cc7" />

En el diseño del sistema de adopción de mascotas se implementó el **patrón de diseño Observer** con el objetivo de gestionar la comunicación entre distintos actores del sistema cuando ocurren eventos relevantes dentro de un **Shelter** o durante un **AdoptionProcess**.

El patrón Observer establece una relación **uno a muchos** entre objetos, permitiendo que cuando un objeto cambia su estado, todos los objetos que dependen de él sean notificados automáticamente. Esto permite mantener un **bajo acoplamiento entre componentes** y facilita la escalabilidad del sistema.

### Rol del Subject

En este modelo, el **Shelter** actúa como el **Subject** del patrón. Esta clase es responsable de generar eventos y notificar cambios a los observadores registrados.

Para ello, el Shelter implementa la interfaz `Subject`, que define los siguientes métodos:

- `addObserver(Observer o)`
- `removeObserver(Observer o)`
- `notifyObservers()`

Estos métodos permiten registrar observadores, eliminarlos y notificarles cuando ocurre un cambio relevante dentro del sistema.

### Rol de los Observers

Los actores que necesitan recibir notificaciones implementan la interfaz **Observer**, la cual define el método:

### Uptade()

Este método es ejecutado automáticamente cuando el Subject genera una notificación.

Dentro del sistema, los principales observadores son:

- **Veterinarian**
- **Adopter**

Los observadores pueden recibir notificaciones en los siguientes escenarios:

**Eventos del Shelter**
- Creación de nuevos eventos como talleres, ferias de adopción u otras actividades organizadas por el refugio.

**Cambios en procesos de adopción**
- Actualizaciones en el estado de un `AdoptionProcess`.
- Notificaciones sobre solicitudes de adopción (`AdoptionRequest`).

De esta forma, tanto **veterinarios** como **adoptantes** pueden mantenerse informados sobre actividades importantes dentro del sistema.

### Beneficios 

La implementación del patrón proporciona varias ventajas dentro de la arquitectura del sistema:

- **Desacoplamiento entre componentes**, ya que el Shelter no necesita conocer detalles específicos de los objetos que reciben las notificaciones.
- **Mayor extensibilidad**, permitiendo agregar nuevos tipos de observadores sin modificar la lógica del Subject.
- **Gestión centralizada de eventos**, facilitando la distribución de información relevante dentro del sistema.

