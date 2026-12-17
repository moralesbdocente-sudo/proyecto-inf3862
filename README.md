# Plataforma de datos para recetas y wearables

Proyecto del curso INF3862 Plataformas Big Data para Data Science · Ro Aukan Morales Bravo

**Caso de uso.** Una vista en la app muestra a cada usuario con reloj su balance energético del día (calorías consumidas según las recetas que registra menos calorías gastadas según el reloj) y le sugiere recetas para su siguiente comida, ajustadas a las calorías restantes y a su actividad, ordenadas por la calificación de las reseñas. En la E3, un modelo estima a las 18:00 hora local si el usuario terminará el día con superávit calórico, para sugerirle una cena liviana (y solo recetas veganas verificadas si declaró esa dieta).

## Entregables

| Entrega | Informe | Archivos de apoyo |
|---|---|---|
| E1 · Diseño de datos | [entregas/E1/informe.pdf](entregas/E1/informe.pdf) | — |
| E2 · Ingesta y procesamiento | [entregas/E2/informe.pdf](entregas/E2/informe.pdf) | Notebook [entregas/E2/src/e2_pipeline.ipynb](entregas/E2/src/e2_pipeline.ipynb) · diagrama del DAG en [entregas/E2/anexos/](entregas/E2/anexos/) |
| E3 · Datos para ML y arquitectura final | [entregas/E3/informe.pdf](entregas/E3/informe.pdf) | Notebook [entregas/E3/src/e3_pipeline.ipynb](entregas/E3/src/e3_pipeline.ipynb) (pipeline de la E2 + tabla de modelamiento y modelo base) · diagrama de arquitectura en [entregas/E3/anexos/](entregas/E3/anexos/) |

Registro de decisiones: [decisiones.md](decisiones.md).

## Cómo ejecutar el trabajo

Requisitos: [uv](https://docs.astral.sh/uv/) y Python 3.10 o superior. Probado con Python 3.14 y DuckDB 2.0.1 en Windows y Linux.

1. Obtener los datos según [datos/README.md](datos/README.md).
2. Preparar el entorno desde la raíz del repositorio:
   ```bash
   uv sync
   ```
3. Ejecutar el notebook de la E3 de principio a fin (incluye el pipeline de la E2):
   ```bash
   uv run jupyter nbconvert --to notebook --execute --inplace entregas/E3/src/e3_pipeline.ipynb
   ```
   O abrirlo con `uv run jupyter lab entregas/E3/src/e3_pipeline.ipynb`. El notebook de la E2 (con la medición CSV frente a Parquet y el análisis de escala) se ejecuta igual, cambiando `E3/src/e3_pipeline` por `E2/src/e2_pipeline`.

**Verificar la versión del dataset.** El notebook escribe la tabla de modelamiento en `lakehouse/gold/tabla_modelamiento/corte=2008-02-13/` con un `manifest.json`. Con los mismos datos, el campo `sha256_contenido` debe ser `673c34de1ffb5eec283f99e96fa727b89601761b72ce5a4fd5fbcf8e52deae32`.

El notebook escribe las capas del pipeline en `lakehouse/` (bronze, silver, gold y el modelo en `modelos/`), carpeta que no se sube al repositorio. En un computador con poca memoria se puede limitar la que usa DuckDB con la variable de entorno `DUCKDB_MEMORY_LIMIT` (por ejemplo, `2GB`).

## Estructura

```
README.md · pyproject.toml · uv.lock · decisiones.md
datos/README.md          instrucciones para obtener los datos
entregas/E1/             informe de la E1
entregas/E2/             informe, notebook (src/) y anexos de la E2
entregas/E3/             informe, notebook (src/) y diagrama de arquitectura (anexos/) de la E3
```
