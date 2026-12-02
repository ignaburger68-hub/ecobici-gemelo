# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 10:59 (hora de Ciudad de México).

## Último pronóstico: 02/12 10:59 a 11:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 119 Turín-Abraham González | 0 / 18 | 0.96 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 18 | 0.92 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (17/19) a 555 (0/26)
2. Llevar **8 bicis** de 113 (13/14) a 270 (0/25)
3. Llevar **9 bicis** de 116 (15/21) a 107-108 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1100 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
