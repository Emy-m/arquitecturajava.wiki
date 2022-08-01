# Creacion del proyecto con Intellij

1. Dentro del IDE ir a "New Project".
2. Seleccionar "Java Enterprise" en la lista de la izquierda, darle un nombre y ubicacion al proyecto.
3. En la opcion "Project Template" seleccionar "Web application".
4. En la opcion "Application server" seleccionar "Tomcat 9.0.*", obtenido de este [enlace](https://tomcat.apache.org/download-90.cgi).
5. Luego dejar "Java", "Maven", "JUnit".
6. En la opcion "Group" a preferencia, en este repositorio se uso "com.arqjava".
7. En la opcion "Artifact" a preferencia, en este repositorio se uso "hibernate".
8. En la opcion "Project JDK" seleccionar la 1.8, es la que se uso en este repositorio.
9. Seleccionar "Next".

![puntos1-9](https://user-images.githubusercontent.com/57424038/182194283-e8e407d8-2392-4cff-9e3e-dd95e7c109b3.png)

10. Version a preferencia, en este repositorio se uso JavaEE 8.
11. Desplegar "Specifications" y agregar la dependencia "Persistence (JPA)".
12. Desplegar "Implementations" y marcar las dependencias "Hibernate".

![puntos10-12](https://user-images.githubusercontent.com/57424038/182193938-36661d3e-3cf3-4ee1-ba74-87da03787c46.png)

