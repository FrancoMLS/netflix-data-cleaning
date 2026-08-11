# Limpieza y Transformación de Datos — Netflix Titles

## Objetivo

Preparar el dataset público de [Netflix Titles](https://www.kaggle.com/) para su análisis,
identificando y resolviendo problemas de calidad de datos: valores faltantes, tipos de datos
incorrectos, columnas sin valor analítico, y datos "mezclados" que impiden su uso directo.

## Dataset

- **Fuente**: Netflix Titles (Kaggle)
- **Filas**: 8,790
- **Columnas originales**: 10 (`show_id`, `type`, `title`, `director`, `country`, `date_added`,
  `release_year`, `rating`, `duration`, `listed_in`)
- **Herramientas**: Python (pandas), Jupyter Notebook en VS Code

## Proceso

### 1. Exploración inicial

Antes de modificar nada, se corrió `df.info()` y `df.isnull().sum()` para entender el estado
del dataset.

**Hallazgo**: esta versión del dataset no presenta valores nulos en ninguna de sus 10 columnas
(8,790 non-null en todas). A diferencia de la versión "clásica" del dataset (que sí trae nulos
en `director`, `cast` y `country`), esta ya viene pre-procesada en ese aspecto. Se documenta este
hallazgo como parte del proceso: verificar la calidad de los datos es tan válido como corregirla.

También se confirmó que `release_year` ya venía como `int64`, por lo que no fue necesaria
conversión de tipo en esa columna.

### 2. Separación de `duration` en número y unidad

**Problema encontrado**: la columna `duration` mezclaba dos unidades de medida distintas según
el tipo de contenido: minutos para películas ("90 min") y temporadas para series ("3 Seasons").
Esto impedía cualquier análisis numérico directo sobre la duración.

**Solución**:
```python
df['duration_num'] = df['duration'].str.extract(r'(\d+)').astype(int)
df['duration_unit'] = df['duration'].str.extract(r'([a-zA-Z]+)')
```

Se verificó la consistencia del resultado agrupando por tipo de contenido:
```python
df.groupby('type')['duration_unit'].unique()
# Movie      -> [min]
# TV Show    -> [Season, Seasons]
```

Esto habilita análisis que antes no eran posibles, como calcular la duración promedio de las
películas o identificar la serie con más temporadas.

### 3. Extracción del género principal desde `listed_in`

**Problema encontrado**: la columna `listed_in` almacena múltiples géneros por título, separados
por coma (ej. "Dramas, International Movies"), lo cual dificulta agrupar o filtrar por un único
género representativo.

**Solución**:
```python
df['genero_principal'] = df['listed_in'].str.split(',').str[0]
```

Se tomó el primer género listado como género principal de cada título.

### 4. Evaluación de `show_id`

Se verificó si la columna `show_id` aportaba información al análisis:
```python
df['show_id'].is_unique  # True
```

Al ser un identificador único por fila sin valor analítico (equivalente a un DNI), se eliminó
del dataset:
```python
df = df.drop(columns=['show_id'])
```

## Resultado final

| Antes | Después |
|---|---|
| 10 columnas originales | 12 columnas |
| `duration` como texto mezclado (min / Seasons) | `duration_num` (int) + `duration_unit` (texto) separados |
| `listed_in` con múltiples géneros por fila | `genero_principal` con un género único por fila |
| `show_id` sin uso analítico | Columna eliminada |


| duration_num | duration_unit |
|---|---|
| 90 | min |
| 1 | Season |
| 1 | Season |
| 91 | min |
| 125 | min |

## Cómo correrlo

1. Clonar el repositorio
2. Instalar dependencias: `pip install pandas`
3. Abrir `analisis.ipynb` en Jupyter o VS Code
4. Ejecutar las celdas en orden

## Próximos pasos

Este dataset limpio queda listo como base para el proyecto de análisis exploratorio
(preguntas de negocio) y visualización.
