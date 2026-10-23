## Guia de Integracion: Shipment Service
El microservicio de envios (Shipment Service) esta configurado para descargar sus variables de entorno, puertos y credenciales de base de datos directamente desde el Config Server.
Para facilitar el trabajo en entornos de desarrollo local, el sistema fue diseñado con una arquitectura tolerante a fallos. A continuacion, se detallan las dos formas de levantar el servicio.
### Opcion A: Arquitectura Completa (Recomendada)
Esta opcion levanta todos los componentes y asegura que el microservicio consuma las variables centralizadas, simulando el comportamiento de produccion.
1. Actualizar el repositorio: Posicionate en la rama develop del proyecto Shipment Service y ejecuta un git pull para obtener las ultimas configuraciones.
2. Levantar la base de datos: Abre una terminal en la raiz del Shipment Service y levanta unicamente el contenedor de MySQL:
`docker-compose up -d mysql`

_Nota: El contenedor shipment-mysql estara disponible en el puerto local 3308._

3. Iniciar el Config Server: Abre este proyecto (LogiRock-ConfigServer) en tu entorno de desarrollo (IDE) y ejecutalo. Confirma en la consola que haya arrancado en el puerto 8088.
4. Iniciar el Shipment Service: Abre el proyecto de envios en tu IDE y dale a ejecutar. Resultado esperado: La consola indicara que se obtuvo la configuración desde el puerto 8088 y el servicio de envios levantara en el puerto 8080.
### Opcion B: Modo de Respaldo (Fallback local)
1. Si necesitas desarrollar rapidamente y no deseas o no puedes levantar el Config Server, el Shipment Service cuenta con credenciales de respaldo inyectadas en su archivo local.
2. Levantar la base de datos: Ejecuta docker-compose up -d mysql en la raiz del Shipment Service.
3. Iniciar el Shipment Service: Ejecuta la aplicacion directamente desde tu IDE sin levantar el Config Server.
4. Resultado esperado: La consola arrojara una advertencia (Warning) indicando un error de conexion (Connection refused) con el puerto 8088. El sistema ignorara este error y utilizara las variables locales inyectadas mediante spring.config.import=optional para conectarse a la base de datos en el puerto 3308.
