# Modelo conceptual con patrón Observer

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




