El objetivo principal de usar este enfoque (aunque básico) de encapsular los servicios y compartirlos
según sea necesario fue evitar el uso de Singletons, que han empezado a cuestionarse por problemas
relacionados principalmente a testeabilidad y extensibilidad/ mantenibilidad de código

- LoggingService/ Logger

Utilicé un protocolo de base y luego implementé un logger específico utilizando la librería os,
disponible en las últimas versiones de iOS. Pensaba generar otro utilizando SwiftyBeaver, con
retro compatibilidad para versiones anteriores pero lamentablemente no pude por temas de tiempos

- UserManager/ RealmUserManager

Encapsulé las acciones relacionadas con el manejo de usuario en este servicio. Este fue un pequeño
agregado que hice para poder elegir un alias y respaldar tus últimas búsquedas y marcar productos
como favoritos

- NetworkRouter/ URLNetworkRouter

Las llamadas al servidor están dirigidas por esta clase, que puede suplantarse por otra que responda
objectos mockeados por ejemplo. Por otro lado internamente está separada la creación de request usando
objectos del tipo Endpoint, que poseen todos los datos necesarios para construirlas

Además agregué una función especial, fetch, que utiliza la creación de request existente y un Model.Type
opcional en el Endpoint para ya pasear y devolver un array de ese modelo en caso de respuesta exitosa