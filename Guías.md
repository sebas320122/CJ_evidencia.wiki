## Configurar y ejecutar programa

Para poder configurar y ejecutar el programa, se debe seguir los siguientes pasos:
- Instalar Java JDK: https://www.oracle.com/java/technologies/downloads/
- En el repositorio, seleccionar "v1.0" en el apartado Releases
- Descargar Ejecutable.rar
- Extraer ejecutable en ruta de preferencia
- Tras la extracción, seleccionar carpeta "SistemaConsultorio"
- Seleccionar campo de ruta, borrar contenido, y escribir "powershell"
- En powershell escribir el comando: java -jar .\SistemaConsultorio.jar
- Se indicara al usuario que se ha completado la instalacion y pedira nombre y contraseña para poder generar el primer administrador y de ese modo acceder al sistema

## Crear JAR ejecutable

Para generar un nuev JAR (archivo ejecutable) con el código fuente, se debe seguir los siguientes pasos:
- Instalar Java JDK (si no se tiene aun): https://www.oracle.com/java/technologies/downloads/
- Instalar IntelliJ Community: https://www.jetbrains.com/es-es/idea/download/?section=windows
- En el repositorio, seleccionar "v1.0" en el apartado Releases
- Descargar "Source code (zip)"
- Extraer ejecutable en ruta de preferencia
- Abrir IntelliJ IDEA
- Abrir proyecto "CJ_evidencia-1.0" en ruta asignada
- Realizar modificaciones deseadas (opcional)
- Seleccionar Main Menu > File > Project Structure
- Seleccionar Artifacts, dar Delete al .jar actual (si hay)
- Seleccionar ahi mismo Add > JAR > From modules with dependencies
- En el campo Main Class seleccionar Browse y escoger Main
- Dar OK y de nuevo OK en la ventana de Project Structure
- Una vez hecho, seleccionar Main Menu > Build > Build Artifacts > SistemaConsultorio.jar > Build
- Despues ir a la carpeta Sistema_Consultorio_jar en el explorador de archivos y comprimirlo en un .zip o .rar
- Habiendo realizado lo anterior solo se debe seguir los pasos de "Configurar y ejecutar programa" para correr el sistema