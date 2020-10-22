Opté por el patrón MVVM de base apoyándome también en Coordinators. Por otro lado quería también implementar
un ServiceLocator para registrar servicios y así inyectar las dependencias pero por un tema de simplicidad y
tiempo finalmente usé un protocolo e inyección en el constructor para encapsular los servicios de uso común

A los efectos de esta prueba los servicios son:

- Logger
- UserManager
- NetworkRouter
