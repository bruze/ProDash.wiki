Opté por el patrón MVVM de base apoyándome también en Coordinators. Por otro lado quería también implementar
un ServiceLocator para registrar servicios y así inyectar las dependencias pero por un tema de simplicidad y
tiempo finalmente usé un protocolo e inyección en el constructor para encapsular los [servicios de uso común](https://github.com/bruze/ProDash/wiki/Servicios)

Por otro lado dividí el proyecto en varias capas, creando un módulo (framework) para cada una:

- Logging
- Model
- Utilities
- Persistence
- Networking

## MAIN COORDINATOR

El punto de arranque de la aplicación lo situé en el AppDelegate. Si bien se que recientemente apareció
el SceneDelegate para separar las responsabilidades, preferí optar por la opción que ya conocía; 
independientemente de esto ya estoy familiarizado con este concepto y empezaré a adoptarlo

Lo que hice fue cancelar el inicio automático interno que se declara en el archivo de proyecto y en lugar
de eso instancié el **MainCoordinator** que maneja la navegación por la app utilizando un navigation controller
y subdelegando tareas a sus _childCoordinators_

A su vez el MainCoordinator es el delegado del navigation controller, de esta manera puede ir "limpiando" flujos
que se cierren. Para esto creé un protocolo a manera de "tag" llamado flow starter para los controller que están
al principio del flujo de su coordinator correspondiente, ya que los flujos pueden tener varios controller, 
y por otro lado el sistema lineal de los _children_ de los controller no me permite un manejo como árbol de los mismos. 
Si bien pensaba en algo más robusto para los efectos de esta prueba lo simplifiqué y básicamente cuando se detecta
que uno de estos controladores se saca del stack de navegación, se elimina su coordinator como hijo del main

## PROGRAMACION REACTIVA

Si bien estoy acostumbrado a usar _RxSwift_, hace tiempo vengo leyendo sobre _Combine_ y al tener los conceptos de base
de RFP claros me animé a utilizarlo, evitando así el peso de la librería nombrada al principio

La verdad fue una buena experiencia y en el futuro salvo requerimiento del proyecto voy a continuar con Combine. Si bien
por temas de tiempo algunas cosas las hice usando delegates, intenté bindear lo más que pude los ViewModels a los Controller

También al adentrarme en Combine quise ver en acción los diffable data source, por lo que la carga en la colección de productos
se hace mediante estos