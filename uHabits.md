# [uHabits](https://github.com/iSoron/uhabits)
Aplicación móvil que ayuda a las personas a crear y mantener sus habitos.

## Detalle técnico
* La aplicación se encuentra desarrollada en java para sistemas operativos Android 4.0.3 o superiores. 
* El código se encuentra bajo licencia 
* La aplicación cuenta con integración continua, actualmente tiene una cobertura de código del 87% y se genera diaramente un apk
![integración continua uhabits](https://1drv.ms/i/s!AvipORpLboOsgoBdj6tRGRoS_jN5mg)

### Funcionalidades
Las funcionalidades que se encontraron en la aplicación después de realizar una navegación por la misma fueron: 
	* Crear habito
		* crear recordatorio / frecuencia del habito
	* Eliminar uno o varios habitos
	* Listar habitos configurados
	* Editar habito
		* Carmbiar recordatorio / frecuencia del habito
	* Marcar habito como realizado en un día espefico
	* Visualizar historial del habito por
		* semana
		* dia
		* mes
		* cuartos 
		* año
	* Visualizar que dias se logró realizar el hábito 
	* visualizar frecuencia del habito
	* Visualizar en que periodo de tiempo el habito fue más fuerte 
	* Archivar uno o varios habitos
		* (deshabilita el habito) 
	* Desarchivar uno o varios habitos
		* (habilita el habiito)
	* Ocultar habitos archivados 
		* En el listado de habitos sale en gris el habito archivado 
	* Cambiar color de uno o más habitos
	* Exportar habitos en archivos csv (se comprimen en .zip) y compartirlos  (ej: a través de correo electrónico)
	* Organizar listado de habitos
		* Manualmente
		* Por nombre 
		* Por color
		* Por puntaje

Los casos de uso que se van a automatizar por medio de la herramienta de automatización son:
	* Crear habito (nombre, recordatorio, frecuencia, color, pregunta  y repetición)
	* Editar habito (nombre, recordatorio, frecuencia, color, pregunta  y repetición)
	* Archivar uno o varios habitos
	* Visualizar que dias se logró realizar el hábito 
	* visualizar frecuencia del habito
	* Visualizar en que periodo de tiempo el habito fue más fuerte 





Documentar la arquitectura de las aplicaciones:
Modelo de despliegue (Tenant - muiti tenant - trier)
Lenguaje de programación
Frameworks usados
Librerias usadas (Dependencias)
Bases de Datos soportadas.
Versiones del sistema operativo soportadas. En el caso de android cual es la versión mínima sobre la que se ejecuta. Para la aplicación web cuales son los sistemas operativos sobre los que puede ser desplegada.