<img width="1356" height="813" alt="modeloconceptualactualizado" src="https://github.com/user-attachments/assets/b5c2ab48-1198-494a-a073-987f31b53974" />

### Imágen realizada con Plant UML
# Patrón de Diseño: Strategy — Proceso de Adopción

Para aplicar el patrón de diseño de Strategy evidenciamos que el proceso de adopción no es siempre igual: puede ser un caso estándar, uno urgente, o uno con una mascota con necesidades especiales. Cada uno de estos casos requiere un tratamiento distinto, pero todos comparten la misma acción de fondo, que es procesar una adopción.

Para representar eso, se define una **interfaz** llamada `IAdoptionStrategy`. Esta interfaz declara un único comportamiento, `processAdoption`, que recibe la mascota y el adoptante involucrados. La interfaz no dice cómo se procesa la adopción, esta establece que cualquier clase que la implemente debe ser capaz de hacerlo.

A partir de esa interfaz se crean tres clases concretas, cada una representando una variante del proceso:

- StandardAdoptionStrategy implementa el flujo normal de adopción.
- UrgentAdoptionStrategy implementa el flujo para casos que deben resolverse rápidamente.
- SpecialNeedsAdoptionStrategy implementa el flujo para mascotas que requieren condiciones adicionales por parte del adoptante.

Las tres cumplen el mismo contrato (implementan `IAdoptionStrategy`), pero cada una define su propia versión de `processAdoption`.

La clase `Adoption` no conoce estos detalles. Esta simplemente guarda una referencia a la interfaz `IAdoptionStrategy` y cuando llega el momento de adoptar, le delega el trabajo a quien esa referencia esté apuntando en ese momento. Cuál estrategia usar se decide antes, según las condiciones del caso, a través del método `setStrategy`.

Gracias a esto, `Adoption` queda desacoplada de la lógica particular de cada tipo de adopción: no necesita un condicional por cada caso, y si en el futuro se necesita un nuevo tipo de adopción, basta con crear otra clase que implemente `IAdoptionStrategy`, sin tocar nada de lo que ya existe.