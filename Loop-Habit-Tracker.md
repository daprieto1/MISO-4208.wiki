# [Loop Habit Tracker](https://github.com/iSoron/uhabits)
Aplicación móvil que ayuda a las personas a crear y mantener sus hábitos.

## Detalle técnico
* La aplicación se encuentra desarrollada en java para sistemas operativos **Android** 4.0.3 o superiores. 
* la aplicación es un software libre, se puede modificar y distribuir bajo la licencia GNU General Public License
* La aplicación cuenta con integración continua. Actualmente tiene una cobertura de código del 87% y se genera diaramente un apk
![integración continua uhabits](https://github.com/daprieto1/MISO-4208/blob/master/WikiImages/LoopHabitTraker/CI.PNG)

### Funcionalidades
Las funcionalidades que se encontraron en la aplicación después de realizar una navegación por la misma 
  * Crear hábito
  * Crear recordatorio / frecuencia del hábito
  * Eliminar uno o varios hábitos
  * Listar hábitos configurados
  * Editar hábito
      * Carmbiar recordatorio / frecuencia del hábito
  * Marcar hábito como realizado en un día espefico
  * Visualizar historial del hábito por:
      * Semana
      * Día
      * Mes
      * Cuartos 
      * Año
  * Visualizar que días se logró realizar el hábito 
  * Visualizar frecuencia del hábito
  * Visualizar en que periodo de tiempo el hábito fue más fuerte 
  * Archivar uno o varios hábitos (deshabilita el hábito) 
  * Desarchivar uno o varios hábitos (habilita el hábito)
  * Ocultar hábitos archivados 
  * Cambiar color de uno o más hábitos
  * Exportar hábitos en archivos csv (se comprimen en .zip) y compartirlos  (ej: a través de correo electrónico)
  * Organizar listado de hábitos
      * Manualmente
      * Por nombre 
      * Por color
      * Por puntaje
GH

Los casos de uso que se van a automatizar por medio de la herramienta de automatización son:
  * Crear hábito (nombre, recordatorio, frecuencia, color, pregunta  y repetición)
  * Editar hábito (nombre, recordatorio, frecuencia, color, pregunta  y repetición)
  * Archivar uno o varios hábitos
  * Visualizar que días se logró realizar el hábito 
  * Visualizar frecuencia del hábito
  * Visualizar en que periodo de tiempo el hábito fue más fuerte 





Documentar la arquitectura de las aplicaciones:
Modelo de despliegue (Tenant - muiti tenant - trier)
Lenguaje de programación
Frameworks usados
Librerias usadas (Dependencias)
Bases de Datos soportadas.
Versiones del sistema operativo soportadas. En el caso de android cual es la versión mínima sobre la que se ejecuta. Para la aplicación web cuales son los sistemas operativos sobre los que puede ser desplegada.