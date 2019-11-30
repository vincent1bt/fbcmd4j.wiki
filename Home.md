## Acerca de

**fbcmd4j** permite usar la api de Facebook para ejecutar tareas como obtener el feed de un usuario o publicar un estado desde la terminal.

## Proyecto

![Diagrama](https://res.cloudinary.com/vincent1bt/image/upload/v1575073524/diagrama_bke6el.png)

Este proyecto incluye dos clases:

### LoadHelper
La clase **LoadHelper** tiene tres métodos:

* **getInstance:** Crea la instancia de Facebook de la librería **facebook4j** para poder ejecutar las tareas.
* **loadConfiguration:** Carga la configuración por defecto desde el archivo **fbcmd4j.properties**
* **createConfiguration** Crea una configuración con los datos del usuario.

### Main
Esta clase ejecuta el programa principal y le pregunta al usuario qué acción desea ejecutar, con ayuda de la clase **LoadHelper** se crear una instancia de Facebook, esta estancia tiene los métodos necesarios para ejecutar las tareas.

## Guías

Si se quiere compilar desde la terminal usar el siguiente comando:

```
 javac org/fbcmd4j/Main.java -d . org/fbcmd4j/LoadHelper.java -cp "lib/facebook4j-core-2.4.13.jar:lib/log4j-api-2.12.1.jar:lib/log4j-core-2.12.1.jar"
```

Para crear el archivo **jar**:

```
jar cfm Main.jar Manifest.txt org/fbcmd4j/Main.class org/fbcmd4j/helper/LoadHelper.class lib log4j2.xml
```

Para ejecutar la aplicación desde la terminal:
```
java -cp .:"lib/facebook4j-core-2.4.13.jar:lib/log4j-api-2.12.1.jar:lib/log4j-core-2.12.1.jar" org.fbcmd4j.Main
```

Ejecutar la aplicación usando el archivo jar:

```
java -jar Main.jar
```

Para poder ejecutar todas las tareas se necesita un token de tipo **userToken**, cuando se crea la aplicación en [https://developers.facebook.com/apps](https://developers.facebook.com/apps) se pueden solicitar permisos extras para poder acceder al feed del usuario y publicar en su perfil.