# Deber 1
## Diego Merino
## ¿Qué es un estilo arquitectónico?
Son estructuras fundamentales de sistemas de software, que proponen pautas para el desarrollo de software.
Los estilos serían soluciones específicas para software, en donde se enfoca en cómo se van a crear las capas y módulos del software y a su vez cómo se van a comunicar e implementar los distintos módulos para una interacción adecuada de los mismos.
## Arquitectura basada en componentes
Este estilo se enfoca en la descomposición de los componentes en funciones individuales o lógicos, en donde se consiga una comunicación por medio de interfaces, donde se espera conseguir un nivel de abstracción alto y dividir el problema en problemas pequeños donde cada uno de ellos se asocian a los componentes de particiones.
* El sistema se descompone en ser reusable y que las unidades de componentes sean encapsulados.
* Cada componente tiene su propia interfaz donde están los puertos requeridos y los que la interfaz proveerá, pero manteniendo oculta su implementación.
* Los componentes puede ser extendidos sin que se requiera modificar el código o diseño de componentes existentes.

## Estilo orientado a servicios
Define formas en las cuales los componentes ser reutilizables y interoperables mediante interfaces de servicio, al usar estándares de interfaces y arquitecturas permite que los nuevos servicios sean incorporados a las aplicaciones. Algunos de los beneficios son:
* Flexibilidad.
* Servicios compartidos.
* Agilidad de negocios.
## Microservicios
La arquitectura de microservicios es la que estructura la aplicación como una colección de servicios, en donde se dividen en elementos pequeños e independientes, con eso se logra que funcionen por separado y también en el caso de que tengan fallas lo hagan por separado. Además busca la forma de reestructurar los equipos de desarrollo y cómo se comunican los servicios entre sí para poder estar preparados en el caso de fallas, expansiones al futuro o nuevas funciones para ser integradas.
## Referencias
* https://www.redhat.com/es/topics/cloud-native-apps/what-is-service-oriented-architecture
* https://medium.com/omarelgabrys-blog/component-based-architecture-3c3c23c7e348
* https://www.redhat.com/es/topics/microservices/what-are-microservices
