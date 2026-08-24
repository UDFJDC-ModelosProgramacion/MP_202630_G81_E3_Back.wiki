
<img width="1321" height="827" alt="image" src="https://github.com/user-attachments/assets/52f624dd-11f0-4637-b70f-06600b8ad164" />
### Imágen realizada con plant UML

## Observer — Notificaciones de Adopción

Hay varios eventos en el sistema que interesan a más de una persona a la vez:

- Cuando el estado de una "Adoption" cambia (por ejemplo, pasa a "en convivencia de prueba" o a "completada"), le interesa tanto al "Adopter" como al "Veterinarian" asignado.
- Cuando se acerca la fecha de una vacuna en "VaccinationRegistration", le interesa al "Veterinarian" y también al "Adopter".
- Cuando el "Shelter" agrega un nuevo "EventCalendar" (una feria de adopción, una jornada de vacunación), le interesa a todos los adoptantes registrados.

## Aplicando el patrón

El patrón Observer separa esto en dos roles:

- El sujeto (Subject): la entidad que cambia de estado y "avisa" cuando eso ocurre. Mantiene una lista de observadores registrados y expone la forma de agregarlos, quitarlos y notificarlos.
- Los observadores (Observers): las entidades que quieren enterarse cuando el sujeto cambia, sin que el sujeto necesite conocer los detalles internos de cada una. El sujeto solo sabe que implementan un contrato común de "recibir aviso"; cada observador decide qué hacer con ese aviso.

Con esto, el sujeto ya no necesita saber si quien está observando es un adoptante, un veterinario, o en el futuro un módulo de estadísticas del refugio. Solo recorre su lista de observadores y les avisa que algo cambió.

La clase "Notification" pasaría a ser el resultado de que un observador reaccionó a un aviso del sujeto — no el mecanismo de aviso en sí. El Observer es lo que dispara la creación de la notificación, no la notificación misma.

## Cambios realizados
La responsabilidad de algunas clases fue modificada, la clase "INotifiable" fue agregada, es una nueva interfaz que deben cumplir todas las clases que quieran enterarse cuando algo cambia en una adopción.
Su función es que Adoption pueda hablarle a cualquier observador sin saber si del otro lado hay un Adopter, un Veterinarian o, en el futuro, cualquier otra clase. Mientras esa clase implemente update(), Adoption puede notificarla.

Adopter y Veterinarian — ahora implementan INotifiable cada una debe tener su propia versión de update(message).

- Adopter.update() podría, por ejemplo, generar una Notification para que el adoptante la vea en la app cuando su adopción cambia de estado.
- Veterinarian.update() podría registrar internamente que debe revisar el caso, o generar un recordatorio de seguimiento.

Adoption — ahora actúa como sujeto (Subject)

- observers (atributo): una lista donde guarda a todos los INotifiable interesados en esa adopción — normalmente el Adopter y el Veterinarian asignados.
- addObserver() / removeObserver(): métodos para inscribir o quitar observadores de esa lista, típicamente cuando se crea la adopción o se reasigna un veterinario.
- notifyObservers(): recorre la lista de observadores y le llama update() a cada uno. Se invoca internamente cada vez que cambia el status de la adopción (por ejemplo, de "en trámite" a "completada").

