# Equipo de Desarrollo
## Nombre del Equipo: LogiRock
Integrantes:
* Fernández, José Manuel
* Flores, José Maximiliano
* Fuentes, Brisa Florencia

## Proposito de esta Documentacion
El proposito principal de documentar este microservicio para la posteridad radica en su rol como columna vertebral de nuestra arquitectura distribuida. Al centralizar las configuraciones (credenciales, puertos, variables de entorno) en un unico repositorio, eliminamos la redundancia, evitamos la exposicion de datos sensibles en el codigo fuente y facilitamos el despliegue en multiples entornos.
Dejar este registro asegura que futuros desarrolladores, mantenedores o profesores evaluadores comprendan rapidamente como funciona nuestra inyeccion de configuraciones en la nube y como este servicio gobierna al resto del ecosistema de LogiRock, permitiendo escalar el proyecto sin conflictos de infraestructura.

## Indice y Guias de Integracio
A continuacion se detallan las guias tecnicas para comprender la arquitectura y conectar los distintos microservicios a este servidor central:

[Guia de Integracion: Como vincular y levantar el Shipment Service localmente](https://github.com/LogiRock/config-server/wiki/Guia-de-Integraci%C3%B3n:-Como-vincular-y-levantar-el-Shipment-Service-localmente.md)

(Nota: A medida que se desarrollen nuevos microservicios, sus respectivas guias de integracion deberan ser añadidas a este indice).