# Plataforma de datos para recetas y wearables

Proyecto del curso INF3862 Plataformas Big Data para Data Science · Ro Aukan Morales Bravo

**Caso de uso.** Una vista en la app muestra a cada usuario con reloj su balance energético del día (calorías consumidas según las recetas que registra menos calorías gastadas según el reloj) y le sugiere recetas para su siguiente comida, ajustadas a las calorías restantes y a su actividad, ordenadas por la calificación de las reseñas.

## Entregables

| Entrega | Informe | Archivos de apoyo |
|---|---|---|
| E1 · Diseño de datos | [entregas/E1/informe.pdf](entregas/E1/informe.pdf) | — |
| E2 · Ingesta y procesamiento | [entregas/E2/informe.pdf](entregas/E2/informe.pdf) | Notebook [entregas/E2/src/e2_pipeline.ipynb](entregas/E2/src/e2_pipeline.ipynb) · diagrama del DAG en [entregas/E2/anexos/](entregas/E2/anexos/) |
| E3 · Datos para ML y arquitectura final | Pendiente | — |

Registro de decisiones: [decisiones.md](decisiones.md).

## Cómo ejecutar el trabajo

Requisitos: [uv](https://docs.astral.sh/uv/) y Python 3.10 o superior.

1. Obtener los datos según [datos/README.md](datos/README.md).
2. Preparar el entorno desde la raíz del repositorio:
   ```bash
   uv sync
   ```
3. Abrir y ejecutar el notebook de la E2 de principio a fin:
   ```bash
   uv run jupyter lab entregas/E2/src/e2_pipeline.ipynb
   ```
   O ejecutarlo completo desde la terminal:
   ```bash
   uv run jupyter nbconvert --to notebook --execute --inplace entregas/E2/src/e2_pipeline.ipynb
   ```

El notebook escribe las capas del pipeline en `lakehouse/` (bronze, silver y gold), carpeta que no se sube al repositorio. En un computador con poca memoria se puede limitar la que usa DuckDB con la variable de entorno `DUCKDB_MEMORY_LIMIT` (por ejemplo, `2GB`).

## Estructura

```
README.md · pyproject.toml · uv.lock · decisiones.md
datos/README.md          instrucciones para obtener los datos
entregas/E1/             informe de la E1
entregas/E2/             informe, notebook (src/) y anexos de la E2
entregas/E3/             (pendiente)
```
