![twitter application architecture](https://github.com/user-attachments/assets/255efd67-4437-4a11-8461-d4128a69ef88)

Para el desarrollo de la aplicación se utilizó el framework de Nodes.js: Nest.js. Utilizando este framework junto a Express.js se construyó una API REST para ser consumida por clientes como podría ser una SPA. Para mayor robustez y mantenibilidad del código se utilizó TypeScript con su tipado estático en lugar de plain JavaScript. También, en contexto del challenge, se optó por utilizar el framework Nest.js por la gran velocidad de desarrollo que da utilizar TS/JS vs utilizar frameworks similares con lenguajes más verbose como Spring y Java. Se utilizó Domain Driven Design con su layered architecture y el concepto de use-cases de clean architecture para permitir futuras capas de presentación como podría ser un CLI.

Se utilizaron las 4 capas definidas en DDD y también presentes en clean architecture: 
Capa de presentación con controladores para una API REST y middleware para requests y responses como el auth guard, el exception filter o el hateoas interceptor.
Capa de aplicación con use cases, que funcionan como servicios de aplicación orquestando los distintos servicios de dominio para llevar a cabo funcionalidad.
Capa de dominio, donde viven todas las reglas de negocio de la plataforma. Acá viven todas las entidades y value objects agrupadas en aggregates con sus reglas de negocio e invariantes, y funcionalidad de negocio adicional en servicios de dominio.
Capa de infraestructura con los servicios técnicos, en este caso tiene los repositorios para interactuar con la base de datos de forma abstraída. Gracias a esta capa, la capa de dominio está decoupled de concerns técnicos como la persistencia de datos.
