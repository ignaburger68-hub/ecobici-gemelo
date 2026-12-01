# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 14:15 (hora de Ciudad de México).

## Último pronóstico: 01/12 14:15 a 15:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 1.00 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 1.00 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 15 / 15 | 0.01 | 0.96 | 7-15 |
| 048 Independencia - Azueta | 1 / 10 | 0.93 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.90 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.72 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 2 / 32 | 0.71 | 0.00 | 0-9 |
| 270 De la República-Ponciano Arr | 3 / 30 | 0.69 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 3 / 14 | 0.66 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (15/15) a 256 (0/20)
2. Llevar **13 bicis** de 029 (22/31) a 041 (0/30)
3. Llevar **9 bicis** de 114 (17/20) a 020 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1043 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.060 |
| Persistencia 0/1 | 0.238 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
