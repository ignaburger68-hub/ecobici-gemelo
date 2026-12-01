# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 15:42 (hora de Ciudad de México).

## Último pronóstico: 01/12 15:42 a 16:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.0 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 0 / 30 | 0.97 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 2 / 14 | 0.90 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.89 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 25 | 0.88 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 23 | 0.84 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 28 | 0.83 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 24 | 0.68 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 031 (21/27) a 555 (0/30)
2. Llevar **13 bicis** de 029 (19/31) a 010 (3/25)
3. Llevar **8 bicis** de 116 (16/20) a 118 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1049 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.060 |
| Persistencia 0/1 | 0.238 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
