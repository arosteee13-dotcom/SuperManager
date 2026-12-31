# SuperManager

Prototipo de football manager en **HTML, CSS y JavaScript sin dependencias**.

## Verlo

```bash
python3 -m http.server 5173
# http://127.0.0.1:5173
```

## Incluye

- Menú principal, nueva partida y exportar/importar. Al abrir por primera vez no hay partidas guardadas.
- LaLiga 2026/27: 20 equipos y **529 jugadores activos** con dorsales, rasgos y cesiones reales.
- Plantilla ordenable y ficha de jugador con estadísticas, contrato y palmarés. La ficha muestra el rol actual en la plantilla, calculado según posición, competencia en la plantilla, edad y potencial, y un ranking mundial con posiciones únicas: GRL como base y desempate por rendimiento, potencial, edad y valor de mercado.
- LaLiga con clasificación, jornadas navegables con flechas, Copa del Rey y Supercopa de España funcionando con resultados y eliminatorias, además de rankings de goleadores, asistentes, tarjetas y MVP. La Copa tiene 106 equipos (20 de LaLiga y 86 de categorías inferiores: 20 de Segunda, 21 de Primera Federación, 32 de Segunda Federación, 9 de Tercera Federación y 4 de la Copa Federación) y ocho rondas: ronda previa con 20 clubes de las categorías inferiores; primera eliminatoria con los 16 equipos de Primera que no juegan la Supercopa; segunda eliminatoria; dieciseisavos con la incorporación de los cuatro equipos de la Supercopa; octavos; cuartos; semifinales a ida y vuelta; y final neutral. Un equipo de Primera sin Supercopa disputa 6 rondas (7 partidos si llega a la final) y uno de Supercopa, 5 rondas (6 partidos). La Supercopa se juega a cuatro con los campeones y subcampeones de Liga y Copa de la temporada anterior. En la primera temporada las semifinales son Barcelona–Atlético (2 de febrero) y Real Sociedad–Real Madrid (3 de febrero), con la final el 7 de febrero.
- Renovación de contrato con salario exacto, duración, roles y bonus.
- **18 rasgos** (5 de portero y 13 de campo), con efectos en la simulación y menciones cuando influyen.
- Alineación 4-3-3, auto-elección, selector de capitán y simulación minuto a minuto. Las lesiones y sanciones se muestran sobre la ficha táctica del jugador.
- Calendario desplegable desde la fecha del encabezado, con navegación por meses, partidos de liga y copa y detalle del partido seleccionado.
- Autoguardado en `localStorage`. Al terminar una temporada, el botón **Nueva temporada** reinicia Liga, Copa y Supercopa desde cero.

## Datos

- Activos: 301 sin rasgos, 140 con uno, 88 con dos y 16 dorsales **S/D**. Cedidos fuera: 70 con dorsal del club de destino.

## Archivos

`index.html`, `styles.css`, `app.js`, `clubs.js`, `players.js`, `competitions.js`, `loans.js`, `banderas.js` y `world-map.svg`.

## Limitaciones

- Mercado, Club, tienda, editor y nube son todavía de prototipo. La temporada arranca en la Jornada 1 con la clasificación y las estadísticas a cero, y avanza con los partidos; la Copa del Rey y la Supercopa se juegan en sus semanas correspondientes. Las estadísticas individuales de jugadores siguen siendo simuladas.
- El resto de ligas usan datos de ejemplo. En el selector de país solo España y Polonia tienen competiciones cargadas; las eliminatorias completas están implementadas para España. La Copa del Rey usa clubes de categorías inferiores con nombres reales, pero esos clubes no tienen plantilla ni estadísticas individuales. Las sustituciones en directo y la prórroga no están implementadas; las eliminatorias a partido único se deciden por penaltis si terminan empatadas. Las lesiones y las tarjetas rojas de un partido generan bajas de 1 a 3 partidos; no hay entrenamientos.
- Avatares, escudos y logos se cargan directamente desde URLs externas; la app necesita conexión y depende de esos servidores.

## Créditos

Datos y fotos: `Mister/players-db.json`; escudos de clubes: cdn.resfu.com; logos de competiciones: Wikimedia; foto de Carvajal: AS; banderas: Head Manager; mapamundi: `@svg-maps/world` (CC BY 4.0).
