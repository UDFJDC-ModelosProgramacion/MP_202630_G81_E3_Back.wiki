# <img width="1129" height="598" alt="Final UML pet adoptation" src="https://github.com/user-attachments/assets/0e8f3ff7-6c6c-41c3-9e04-78625f8aeea7" />

# Glossary of Terms

## Classes

**Shelter:** Institution where pets available for adoption are housed and managed.

**Pet:** Animal that is available for adoption or may currently be going through the adoption process.

**VaccinationRegistration:** Individual record of a vaccine administered to a pet.

**Veterinarian:** Shelter professional responsible for the pet's medical follow-up.

**Adopter:** Person interested in adopting a pet or who has already adopted one.

**Adoption:** Formal process that establishes a relationship between a pet and an adopter.

**CoexistenceTest:** Trial period during which the adopter lives with the pet before the adoption is formally completed.

**CaseDevolution:** Record of a pet being returned to the shelter.

**Review:** An adopter's opinion about their adoption experience.

**EventCalendar:** Activity organized by the shelter, such as fairs, workshops, or campaigns.

**Notification:** Automatic notification sent to the adopter regarding appointments, vaccinations, follow-ups, or other relevant events.

## Interfaces

**IShelterAdministration:** Contract containing the administrative operations implemented by `Shelter`, such as registering a pet, assigning a veterinarian, and scheduling an event.

**IPetProcesses:** Contract containing operations related to the pet's lifecycle, implemented by `Pet`, such as registering a medical event and starting an adoption process.

## Associations

**pets / veterinarians / events:** The shelter manages its pets, veterinary staff, and events.

**vaccinations:** The pet maintains its vaccination history.

**requests / followUps:** The adopter initiates the adoption process, while the veterinarian supervises it.

**coexistence / devolution:** The adoption process may include a coexistence period and may potentially result in the pet being returned.

**reviews / notifications:** The adopter submits reviews and receives notifications.

## Questions for the Client

1. Can an `Adopter` have multiple simultaneous `Adoption` processes, or can they only have one active adoption at a time?
2. Is the `CoexistenceTest` mandatory for every `Adoption`, or does the `Shelter` decide on a case-by-case basis?
3. What happens to a `Pet`'s `VaccinationRegistration` records if the pet is returned through a `CaseDevolution` and then adopted again? Are they preserved or reset?
4. Can a `Veterinarian` belong to more than one `Shelter`, or are they exclusively associated with a single shelter?
5. If the adoption process for a `Pet` is disputed, is there a specific criterion for resolving the dispute?
6. Are `Review` records associated with a specific `Pet`, `Shelter`, `Veterinarian`, or all of them?
7. Who determines the duration of the `CoexistenceTest`—the system, the `Shelter`, or is it negotiable?
8. Should the operations in `IShelterAdministration` (`registerPet`, `assignVeterinarian`, `scheduleEvent`) be restricted to an "administrator" role within the shelter, or can any staff member execute them?
9. Is the post-adoption process indefinite, or is there a specific time period established for it?
