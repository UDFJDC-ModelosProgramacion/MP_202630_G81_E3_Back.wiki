## Link with Business Rules table
https://udistritaleduco-my.sharepoint.com/:w:/g/personal/bdsantosa_udistrital_edu_co/IQBZmWYlWnD8Rp9n6RP7G1YBATL_iyFrBBAzsp1PCQQdaLc?e=LCLemQ

## Board 

| Entity / Association | Method | Business Rule | Responsible |
| :--- | :--- | :--- | :--- |
| Shelter | Create | A Shelter cannot be created with the same name in the same city. | Juan Gomez |
| Shelter | Update | A Shelter cannot be created without a name and city. A Shelter cannot be updated leaving the name or city empty; the original ID is kept. | Juan Gomez |
| Shelter | Delete | A Shelter cannot be deleted if it has associated pets, veterinarians, or events; it must be empty before deletion. When deleting a Shelter, it is only disassociated from its administrators; they are not deleted, as they can continue managing other shelters. | Juan Gomez |
| Shelter | Read | Must allow getting a Shelter by ID, retrieving all Shelters, and filtering by city. | Juan Gomez |
| Case Devolution | Create | A CaseDevolution cannot be created without a reason. | Juan Gomez |
| Case Devolution | Create | The date of the devolution cannot be earlier than the date of the associated Adoption. | Juan Gomez |
| Case Devolution | Update | An existing CaseDevolution cannot be reassigned to a different Adoption than the original one. | Juan Gomez |
| Case Devolution | Delete | Must confirm that the CaseDevolution exists and validate that it truly belongs to the indicated Adoption before deleting it. | Juan Gomez |
| Case Devolution | Read | Must confirm that the CaseDevolution exists and validate that it truly belongs to the indicated Adoption before deleting it. | Juan Gomez |
| ShelterAdministration | Create | The email must be unique among administrators. | Juan Gomez |
| ShelterAdministration | Create | An administrator can be associated with one or multiple Shelters (N:M). All referenced shelters must exist in the database. | Juan Gomez |
| ShelterAdministration | Update | The email cannot be updated to one already used by a different administrator. | Juan Gomez |
| ShelterAdministration | Delete | An administrator still associated with any Shelter cannot be deleted; they must be disassociated from all first due to the N:M relationship. | Juan Gomez |
| ShelterAdministration | Read | Must allow getting all administrators of a Shelter and all Shelters of an administrator. | Juan Gomez |
| Pet | Create | A pet cannot be created without a name. | Juan Ávila |
| Pet | Create | A pet cannot be created without an associated shelter, and this shelter must exist in the database. | Juan Ávila |
| Pet | Create | A pet cannot be created without an arrival description. Status is not specified upon creation; it is initialized automatically. Its first PetEvent of type ARRIVAL is generated automatically. | Juan Ávila |
| Pet | Update | A pet's shelter cannot be changed if it has an Adoption with an active status. | Juan Ávila |
| Pet | Delete | A pet that has an adoption history (active or past) associated cannot be deleted. | Juan Ávila |
| Pet | Read | Must allow getting a pet by ID, all pets, and filtering available ones by activityLevel and spaceRequirement (advanced search). | Juan Ávila |
| PetEvent | Create | An event cannot be created without an eventType, date, and an existing associated Pet. | Juan Ávila |
| PetEvent | Create | An ARRIVAL type event cannot be created manually; it is automatically generated when the pet is created. | Juan Ávila |
| PetEvent | Update | The pet attribute of an already created event cannot be reassigned. | Juan Ávila |
| PetEvent | Update | An ARRIVAL type event cannot be modified once created. | Juan Ávila |
| PetEvent | Delete | A VACCINATION type event whose date has already passed cannot be deleted. | Juan Ávila |
| PetEvent | Read | Must allow getting the complete event history of a pet ordered chronologically, and filtering them by eventType. | Juan Ávila |
| PetEvent | Read | Must validate that an event consulted, updated, or deleted truly belongs to the indicated Pet. | Juan Ávila |
| Breed | Create | A Breed cannot be created without a name or without associating it to an existing Pet. | Juan Ávila |
| Breed | Create | A Breed cannot be associated with a Pet that already has an assigned breed. | Juan Ávila |
| Breed | Update | An existing Breed cannot be reassigned to a different Pet than the one it is already associated with. | Juan Ávila |
| Breed | Delete | A Breed cannot be deleted without first disassociating it from the corresponding Pet. | Juan Ávila |
| Breed | Read | Must allow consulting the breed associated with a pet, and grouping/filtering pets by Breed. | Juan Ávila |
| Adoption Contract | Create / Update | The adoption process cannot be completed if there is no data from the adopter, the pet, and the generated contract. A contract cannot be created without the date and signature of the adopter. | Amaury Ojeda |
| Adoption Requirement | Update | The adoption requirements cannot be completed if the prerequisites are not fulfilled (minimum required space, etc.). | Amaury Ojeda |
| Adopter | Create | Validates name and phone, then saves the adopter. | Brayan Santos |
| Adopter | Read | `getAdopters()` retrieves all; `getAdopter(id)` retrieves one by ID or throws `EntityNotFoundException`. | Brayan Santos |
| Adopter | Update | Validates name and phone, confirms that the adopter exists, keeps the ID and saves. | Brayan Santos |
| Adopter | Delete | Confirms that it exists; if it has associated adoptions, it throws `IllegalOperationException` (an adopter with an active history cannot be deleted); if not, it deletes. | Brayan Santos |
| Review | Create | Validates comments and score, confirms that the parent Adoption exists, associates the review to that adoption, and saves. | Brayan Santos |
| Review | Read | `getReviews(adoptionId)` retrieves all reviews for that adoption; `getReview(adoptionId, reviewId)` retrieves one and validates it belongs to that adoption. | Brayan Santos |
| Review | Update | Validates comments and score, confirms that adoption and review exist and that the review belongs to that adoption, keeps the ID and saves. | Brayan Santos |
| Review | Delete | Confirms that adoption and review exist and that the review belongs to that adoption, then deletes. | Brayan Santos |
| Notification | Create | Validates content and date, confirms that the parent Shelter exists, associates the notification to that shelter, and saves. | Brayan Santos |
| Notification | Read | `getNotifications(shelterId)` retrieves all notifications for that shelter; `getNotification(shelterId, notificationId)` retrieves one and validates it belongs to that shelter. | Brayan Santos |
| Notification | Update | Not included because it should not be modified. | Brayan Santos |
| Notification | Delete | Confirms that shelter and notification exist and that the notification belongs to that shelter, then deletes. | Brayan Santos |
| Veterinarian | Create | A veterinarian cannot be created without an ID or with an already existing ID. A veterinarian cannot be created without a name. A veterinarian cannot be created without a specialty. The veterinarian must be linked to a shelter. | Alejandro Lozano |
| Veterinarian | Update | The shelter of a veterinarian cannot be updated if they have an active adoption process. | Alejandro Lozano |
| Veterinarian | Delete | A veterinarian cannot be deleted if they have an active adoption process. | Alejandro Lozano |
| EventCalendar | Create | An event cannot be created for a past day. An EventCalendar cannot be created without a name. An EventCalendar cannot be created without a date. | Alejandro Lozano |
| EventCalendar | Update | An EventCalendar cannot be updated if it coincides with the current day. | Alejandro Lozano |
| EventCalendar | Delete | An EventCalendar cannot be deleted if it coincides with the current day. | Alejandro Lozano |
| Coexistence Test | Delete | An EventCalendar cannot be deleted if it coincides with the current day. | Alejandro Lozano |