# <img width="1129" height="598" alt="Final UML pet adoptation" src="https://github.com/user-attachments/assets/0e8f3ff7-6c6c-41c3-9e04-78625f8aeea7" />

**Glosario de términos**

**Clases**

Shelter: institución donde se alojan y gestionan las mascotas en adopción.
Pet: animal disponible o que puede estar en proceso de adopción.
VaccinationRegistration: registro individual de una vacuna aplicada a una mascota.
Veterinarian: profesional del refugio responsable del seguimiento médico.
Adopter: persona interesada en adoptar o que ya adoptó una mascota.
Adoption: proceso formal que vincula una mascota con un adoptante.
CoexistenceTest: período de prueba del adoptante con la mascota antes de formalizar la adopción.
CaseDevolution: registro de una mascota devuelta al refugio.
Review: opinión de un adoptante sobre su experiencia.
EventCalendar: actividad organizada por el refugio (ferias, talleres, campañas).
Notification: aviso automático al adoptante (citas, vacunas, seguimientos).

**Interfaces**

IShelterAdministration: operaciones administrativas que Shelter implementa (registrar mascota, asignar veterinario, programar evento).
IPetProcesses: contrato de operaciones sobre todo lo relacionado de la vida de la mascota que Pet implementa (registrar evento médico, iniciar adopción).

**Asociaciones**

pets / veterinarians / events: el refugio administra sus mascotas, personal veterinario y eventos.
vaccinations: la mascota acumula su historial de vacunación.
requests / followUps: el adoptante inicia la adopción; el veterinario supervisa.
coexistence / devolution: la adopción puede pasar por convivencia y, posiblemente, devolución.
reviews / notifications: el adoptante genera opiniones y recibe avisos.

**Preguntas al cliente**
¿Un Adopter puede tener varias Adoption simultáneas o solo una activa a la vez?
¿El CoexistenceTest es obligatorio para toda Adoption o el Shelter decide caso por caso?
¿Qué pasa con las VaccinationRegistration de una Pet si es devuelta (CaseDevolution) y luego re-adoptada — se conservan o se reinician?
¿Un Veterinarian puede pertenecer a más de un Shelter, o es exclusivo de uno?
Si el proceso de adopción de un pet esta disputado, ¿existe algún criterio para desempatar?
¿Las Review se asocian a una Pet específica, a un Shelter, Veterinarian o a todos?
¿Quién define la duración del CoexistenceTest — el sistema, el Shelter, o es negociable?
¿Las operaciones de IShelterAdministration (registerPet, assignVeterinarian, scheduleEvent) deben quedar restringidas a un rol de "administrador" dentro del refugio, o cualquier miembro del personal puede ejecutarlas
¿El proceso post adopción es indefinido o hay un tiempo estipulado? 

