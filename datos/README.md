# Datos del proyecto

Los datasets **no se suben al repositorio**. Para ejecutar el notebook:

1. Descargar desde Canvas la carpeta del curso `datos_proyecto_INF3862`.
2. Copiar su contenido en esta carpeta, de modo que quede así:

```
datos/
  foodcom/
    recipes.parquet
    reviews.parquet
  wearable/
    dispositivos.csv
    comidas.csv
    sesiones.jsonl
    mediciones/AAAA-MM-DD/HH.jsonl.gz
```

Si los datos están en otra carpeta, se puede indicar su ruta con la variable de entorno `DATOS_DIR` antes de abrir el notebook.

## Muestra

El notebook selecciona la muestra automáticamente: 100 de los 300 usuarios con reloj, elegidos al azar con la semilla 42, con todas sus semanas de datos. La lista queda en `lakehouse/muestra_usuarios.csv`. El tamaño de la muestra y la semilla se cambian en la primera celda de parámetros (`N_USUARIOS_MUESTRA`, `SEMILLA`).
