**### ProDash**

ProDash viene de Products Dashboard. Mi idea fue utilizar la función principal de este desafío: buscar, listar y mostrar el detalle de productos, con alguna pequeña extensión para darle más "cuerpo" al entregable:

- Paginado de productos (pull-to-refresh)
- Visualización de productos como grilla o lista
- Marcar productos como favoritos
- Ingreso con alias para persistir el progreso (a modo de user system local muy básico)

Para ver los detalles de implementación recomiendo seguir por la página de [arquitectura](https://github.com/bruze/ProDash/wiki/Arquitectura)
Por otro lado una descripción simple de las [pantallas](https://github.com/bruze/ProDash/wiki/Navegación) que componen los flujos
Algunas cosas quedaron afuera por problemas de tiempos, están [aquí](https://github.com/bruze/ProDash/wiki/Lo-que-quedó-afuera)

Para manejar las dependencias usé CocoaPods, las que usé son:

- RealmSwift: Pensado en la feature de ingresar con un alias que [quedó fuera](https://github.com/bruze/ProDash/wiki/Lo-que-quedó-afuera)
- Kingfisher: Para descarga asíncrona de imágenes

En la sección [Tests](https://github.com/bruze/ProDash/wiki/Tests) está lo relacionado a la calidad de la app