# Modelo conceptual con patrón Observer

## Observer — Notificaciones de Adopción

Hay varios eventos en el sistema que interesan a más de una persona a la vez:

- Cuando el estado de una "Adoption" cambia (por ejemplo, pasa a "en convivencia de prueba" o a "completada"), le interesa tanto al "Adopter" como al "Veterinarian" asignado.
- Cuando se acerca la fecha de una vacuna en "VaccinationRegistration", le interesa al "Veterinarian" y también al "Adopter".
- Cuando el "Shelter" agrega un nuevo "EventCalendar" (una feria de adopción, una jornada de vacunación), le interesa a todos los adoptantes registrados.



