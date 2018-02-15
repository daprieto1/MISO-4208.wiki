# Estrategía de Pruebas

## Objetivos

* Documentar la arquitectura de las aplicaciones:
    * Modelo de despliegue (Tenant - muiti tenant - trier)
    * Lenguaje de programación
    * Frameworks usados
    * Librerias usadas (Dependencias)
    * Bases de Datos soportadas.
    * Versiones del sistema operativo soportadas. En el caso de android cual es la versión mínima sobre la que se ejecuta. Para la aplicación web cuales son los sistemas operativos sobre los que puede ser desplegada.
* Realizar pruebas exploratorias sobre la aplicación Web y Móviles.
* Definir cuales son los principales casos de uso de cada aplicación.
* Seleccionar los casos de uso que se van a automatizar por medio de la herramienta de automatización.

## Niveles y tipos de pruebas

## Infraestructura de pruebas

### Dolibarr Aplicación Web
* Crear cueanta en Amazon Web Services para usar el Free Trier desplegando maquinas **small** virtuales Ubuntu Server.
* Usar los demos que ofrece Dolibarr por 15 días a través de su portal [Dolibarr Demos](https://www.dolibarr.org/onlinedemo)

### Aplicaciones Móviles
* Instalar los APK's en los dispositivos propios de los miembros del equipo.
* Usar los emuladores provistos por **Android Studio** y desplegar el APK de las aplicaciones allí.