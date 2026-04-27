# LaLiga — MapReduce con Hadoop

## Descripción
Análisis de estadísticas de jugadores de **LaLiga** utilizando el paradigma **MapReduce** con **Apache Hadoop**. Calcula puntuaciones ponderadas por posición (porteros, defensas, mediocampistas, delanteros) para encontrar al mejor jugador de cada equipo en cada demarcación.

## Funcionamiento
- **Mapper**: Agrupa jugadores por equipo.
- **Partitioner**: Separa los datos por posición del jugador (4 particiones).
- **Reducers**: Calcula una puntuación ponderada específica por posición:
  - *Delanteros*: goles, asistencias, regates.
  - *Mediocentros*: asistencias, goles, recuperaciones, pases largos.
  - *Defensas*: duelos ganados/perdidos, tarjetas rojas, intercepciones.
  - *Porteros*: partidos jugados, goles en contra.

## Datos
Dataset CSV con estadísticas de jugadores de LaLiga (`laliga_player_stats_english.csv`).

## Tecnologías
`Java` · `Apache Hadoop` · `MapReduce` · `HDFS`
