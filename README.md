# Urban Flow

## Sprint actual: Sprint_1

## Objetivo
Configurar el entorno de trabajo colaborativo con control de versiones,
establecer la estructura base del proyecto y dejar constancia de los
cambios mediante un sistema de changelog estandarizado.

## Introducción y contexto del Sprint
Este sprint marca el inicio del proyecto Urban Flow. El equipo de trabajo
establece las bases del repositorio compartido: estructura de directorios,
herramientas de versionado y convenciones de trabajo colaborativo.

Dado que múltiples integrantes pueden realizar modificaciones en distintos
momentos, se utiliza Git como sistema de control de versiones vinculado a
una cuenta en la nube (GitHub), garantizando trazabilidad y colaboración
ordenada en cada día de trabajo.

## Conclusión

El dataset `speeding_fines.csv` contiene 4000 registros de multas por exceso de velocidad
registradas entre 2020 y 2024 en distintas ubicaciones.

Del análisis realizado se puede concluir que:

- El **26.11%** de los registros presentan fechas inválidas y el **19.72%** horas inválidas,
  lo que indica problemas en la calidad del dato original.
- Las ubicaciones con mayor cantidad de infracciones son **Av. Libertador** (835),
  **Av. Siempre Viva** (605) y **Ruta 9** (578).
- Los horarios con mayor concentración de multas se dan entre las **09:00 y 10:00 hs**.
- El exceso promedio de velocidad es de **35.39 km/h** sobre el límite permitido.
- El mes de **enero** concentra la mayor cantidad de infracciones.
- Se eliminaron **1982 registros** por contener valores nulos en columnas relevantes.
