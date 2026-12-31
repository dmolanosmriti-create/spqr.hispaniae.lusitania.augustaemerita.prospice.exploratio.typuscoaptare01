# typuscoaptare01-plugin-eclipse

Proyecto Eclipse RCP de ejemplo desarrollado con Maven y Tycho.

## Estructura

El proyecto incluye el plugin `core`, su feature, el sitio de actualización y la definición de la plataforma objetivo.

## Compilación

Requiere Java compatible con la plataforma Eclipse definida en `typuscoaptare01-target-platform/typuscoaptare01-target-platform.target` y Maven. Desde el directorio raíz:

```bash
mvn clean verify
```

## Importación en Eclipse

Importa los proyectos Maven existentes desde el directorio raíz del repositorio y configura la plataforma objetivo desde `typuscoaptare01-target-platform/typuscoaptare01-target-platform.target`.
