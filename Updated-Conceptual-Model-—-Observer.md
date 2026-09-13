
<img width="1321" height="827" alt="image" src="https://github.com/user-attachments/assets/52f624dd-11f0-4637-b70f-06600b8ad164" />
### Imágen realizada con plant UML

## Observer — Adoption Notifications

There are several events in the system that are relevant to more than one person at the same time:

* When the status of an `Adoption` changes (for example, when it moves to "trial coexistence" or "completed"), both the `Adopter` and the assigned `Veterinarian` are interested in this change.
* When the date of a vaccine in `VaccinationRegistration` is approaching, both the `Veterinarian` and the `Adopter` are interested in this information.
* When the `Shelter` adds a new `EventCalendar` event (such as an adoption fair or a vaccination campaign), all registered adopters are interested in it.

## Applying the Pattern

The Observer pattern separates this functionality into two roles:

* **Subject:** The entity whose state changes and that sends notifications when a change occurs. It maintains a list of registered observers and provides methods to add, remove, and notify them.
* **Observers:** The entities that want to be informed when the subject changes, without the subject needing to know their internal details. The subject only knows that they implement a common "notification" contract; each observer decides what to do when it receives the notification.

With this approach, the subject no longer needs to know whether the observer is an adopter, a veterinarian, or, in the future, a shelter statistics module. It simply iterates through its list of observers and notifies them that something has changed.

The `Notification` class would become the result of an observer reacting to a notification from the subject, rather than being the notification mechanism itself. The Observer pattern triggers the creation of the notification; the notification itself is not the Observer mechanism.

## Changes Made

The responsibilities of some classes were modified. The `INotifiable` interface was added as a new interface that must be implemented by all classes that need to be informed when something changes in an adoption.

Its purpose is to allow `Adoption` to communicate with any observer without knowing whether it is an `Adopter`, a `Veterinarian`, or any other class that may be added in the future. As long as the class implements `update()`, `Adoption` can notify it.

### Adopter and Veterinarian

Both classes now implement `INotifiable`, and each one must provide its own implementation of `update(message)`.

* `Adopter.update()` could, for example, generate a `Notification` that the adopter can view in the application when their adoption status changes.
* `Veterinarian.update()` could internally record that the case needs to be reviewed or generate a follow-up reminder.

### Adoption — Subject

`Adoption` now acts as the **Subject**.

* **`observers` attribute:** A list that stores all `INotifiable` entities interested in that adoption—typically the assigned `Adopter` and `Veterinarian`.
* **`addObserver()` / `removeObserver()`:** Methods used to register or remove observers from the list, typically when the adoption is created or when a veterinarian is reassigned.
* **`notifyObservers()`:** Iterates through the list of observers and calls `update()` on each one. This method is invoked internally whenever the adoption status changes (for example, from "pending" to "completed").


