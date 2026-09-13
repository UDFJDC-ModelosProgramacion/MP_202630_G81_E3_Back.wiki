<img width="1356" height="813" alt="modeloconceptualactualizado" src="https://github.com/user-attachments/assets/b5c2ab48-1198-494a-a073-987f31b53974" />

### Image created with PlantUML

# Design Pattern: Strategy — Adoption Process

To apply the Strategy design pattern, we identified that the adoption process is not always the same: it can be a standard case, an urgent case, or a case involving a pet with special needs. Each of these cases requires different handling, but they all share the same underlying action: processing an adoption.

To represent this, an **interface** called `IAdoptionStrategy` is defined. This interface declares a single behavior, `processAdoption`, which receives the pet and adopter involved in the process. The interface does not specify how the adoption is processed; instead, it establishes that any class implementing it must be capable of performing this operation.

Based on this interface, three concrete classes are created, each representing a different variant of the process:

* `StandardAdoptionStrategy` implements the standard adoption flow.
* `UrgentAdoptionStrategy` implements the flow for cases that need to be resolved quickly.
* `SpecialNeedsAdoptionStrategy` implements the flow for pets that require additional conditions from the adopter.

All three follow the same contract (they implement `IAdoptionStrategy`), but each one defines its own version of `processAdoption`.

The `Adoption` class does not need to know these implementation details. It simply maintains a reference to the `IAdoptionStrategy` interface, and when it is time to process the adoption, it delegates the work to whichever strategy the reference is currently pointing to. The strategy to use is selected beforehand according to the conditions of the case, through the `setStrategy` method.

Thanks to this approach, `Adoption` remains decoupled from the specific logic of each adoption type. It does not need a conditional statement for every possible case, and if a new type of adoption is required in the future, it is enough to create another class that implements `IAdoptionStrategy`, without modifying the existing code.
