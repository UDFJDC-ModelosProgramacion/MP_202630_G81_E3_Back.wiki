# Assigned Entities

## Implementation Responsibilities

| Responsible | Entities | Justification |
|---|---|---|
| **Juan Felipe Gómez** | `Shelter`, `CaseDevolution`, `ShelterAdministrator` | **Shelter:** Stores the shelter's data: `name` and `city`. It is an entity because it is the root of the system; pets, veterinarians, and events managed by the shelter depend on it. It needs to be persisted independently so it can be referenced through multiple relationships (`pets`, `veterinarians`, `events`). **CaseDevolution:** Stores the `date` and `reason` for a pet's return. It is modeled separately from `Adoption` because it represents a different event in time and requires its own history: who returned the pet, when, and why, without overwriting the original adoption data. **ShelterAdministrator:** Stores the `name`, `email`, and `role` of the person managing the shelter. It was chosen as an entity because the actions defined in `IShelterAdministration` need to have a traceable responsible party. |
| Juan Ávila | Pet, PetEvent, Breed | Pet: Stores the pet's profile (name, status, age, sex, size, temperament, description, specialNeeds, photos, filter attributes). Central entity of the domain — most other entities depend on a specific pet. species now lives in Breed, not here. PetEvent: Stores eventType, date, and description for any significant event in a pet's life (vaccination, accident, illness, surgery, arrival at the shelter). Replaces VaccinationRegistration: vaccination is now just one event type among others, giving a single history per pet instead of one entity per event type. Separated from Pet since a pet has multiple events (0..*) over time. Breed: Stores name and description, linked one-to-one with Pet. Normalizes species/breed data to avoid duplication and enable efficient filtering (findByBreed). |
| **Amaury Ojeda** | `Adoption`, `AdoptionRequirement`, `AdoptionContract` | **Adoption:** Stores `date`, `status`, the strategy used (`strategy`), and the list of observers (`observers`). It is the core of the business logic: it connects `Adopter` with `Pet`, applies the Strategy pattern to determine how the adoption is processed, and notifies the observers. It needs to be its own entity because it has its own lifecycle, state, and behavior. **AdoptionRequirement:** Stores `description`, `fulfilled`, and `documentUrl`. It is modeled separately because an adoption can have multiple requirements (`0..*`) that are fulfilled independently and at different times. This allows the progress of each requirement to be tracked separately. **AdoptionContract:** Stores `signedDate`, `terms`, and `signatureAdopter`. It is separated from `Adoption` because it represents the formal completion of the process, with its own signing date and content. |
| **Brayan Santos** | `Adopter`, `Review`, `Notification` | **Adopter:** Stores the `name` and `phone` of the person adopting a pet. It is an entity because the same adopter can have multiple requests or adoptions over time (`requests 0..*`) and needs an independent identity to track `followUps` and associate reviews. **Review:** Stores `comments` and `score`. It is separated from `Adopter` and `Adoption` because an adoption can have multiple reviews (`0..*`), each with its own author and timestamp. **Notification:** Stores `content` and `date`. It is modeled as an independent entity because it implements the Observer pattern: each notification is a dynamically generated event that should be recorded in its own history. |
| **David Lozano** | `Veterinarian`, `EventCalendar`, `CoexistenceTest` | **Veterinarian:** Stores the `name` and `specialty` of the veterinarian. It is an entity because a veterinarian attends to multiple pets and participates in multiple vaccination records and events (`0..*`), so it needs to exist independently and be referenced through multiple relationships. **EventCalendar:** Stores the `type` and `date` of an event. It is separated from `Shelter` because a shelter can schedule multiple events (`0..*`) over time, each with its own type and date. **CoexistenceTest:** Stores `startDate` and `result`. It is modeled separately from `Adoption` because it is a coexistence test that takes place at a specific point in the process and produces its own result, which must be recorded independently of the adoption's general status. |

## Newly Proposed Entities

### 1. `ShelterAdministrator`

The `IShelterAdministration` interface (`registerPet`, `assignVeterinarian`, `scheduleEvent`) describes management operations, but no actor performs them in the current model. This entity is needed to ensure the traceability of administrative actions, making it possible to identify who registered or managed each operation.

### 2. `Breed`

Currently, `species` in `Pet` is handled only as a `String`. Turning this information into a catalog through `Breed` allows the data to be normalized and enables searches and filters by breed and species, which are common requirements in this type of system.

### 3. `AdoptionRequirement`

Represents the requirements and documents that an `Adopter` must fulfill before an `Adoption` can be approved, such as an ID document, proof of address, among others. This entity allows the `requests` relationship between `Adopter` and `Adoption` to be formalized and controlled.

### 4. `AdoptionContract`

Represents the formal agreement signed when an adoption is completed. It contains information such as the date, terms, and adopter's signature. This entity allows the `Adoption` lifecycle to be formally completed.