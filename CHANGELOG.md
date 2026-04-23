REGISTRO DE CAMBIOS
Sprint_1 - Día 2 — Descarga y análisis del dataset raw
Agregado
- Descarga del dataset speeding_fines.csv
- Almacenamiento en data/raw
- Visualización de las 5 primeras filas
- Análisis de tipos de datos
- Conteo de valores nulos

Sprint_1 - Día 3 — Normalización y limpieza de datos
Agregado
- Normalización de fechas al formato YYYY-MM-DD
- Normalización de horas al formato 24hs
- Normalización de ubicaciones
- Normalización de patentes
- Eliminación de filas con valores relevantes vacíos
- Detección y eliminación de outliers en velocidad_registrada y velocidad_maxima
- Creación de columna exceso_velocidad_real
- Creación de columna exceso_velocidad (con tolerancia del 5%)
- Eliminación de filas sin infracción real
- Guardado del dataset limpio en data/interim/speeding_fines.csv
