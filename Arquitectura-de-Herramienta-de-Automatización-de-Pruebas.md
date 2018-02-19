# Arquitectura de Herramienta de Automatización de Pruebas

## Objetivo

* Crear un solo archivo de configuración para automatizar pruebas sobre multiples frameworks y aprovechar lo mejor de cada uno de ellos.
* Contar con un middleware que permita adaptar la filosofía "Write Once Run Everywere" para los frameworks que usamos de puruebas automáticas.

## Diagrama de Casos de Uso

![](https://raw.githubusercontent.com/daprieto1/MISO-4208/master/diagrams/TestAutomationTool/UseCaseDiagram.png)

* **Analyse:** Verificar que el archivo de configuración construido sea válido.
* **Parse:** Obtener el script de ejecución de pruebas para la herramienta especificada en el archivo de configuración.
* **Execute:** Ejecutar la prueba usando el framework de pruebas seleccionado en el archivo de configuración.

## Diagrama de Componentes

![](https://raw.githubusercontent.com/daprieto1/MISO-4208/master/diagrams/TestAutomationTool/ComponentDiagram.png)

## Diagrama de Clases

![](https://raw.githubusercontent.com/daprieto1/MISO-4208/master/diagrams/TestAutomationTool/ClassDiagram.png)