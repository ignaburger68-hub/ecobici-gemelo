# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 13:04 (hora de Ciudad de México).

## Último pronóstico: 01/12 13:04 a 14:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.0 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.99 | 15-20 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 29 | 0.99 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.89 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 1 / 33 | 0.88 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 24 | 0.82 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.81 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (20/20) a 270 (0/29)
2. Llevar **9 bicis** de 113 (14/15) a 041 (2/32)
3. Llevar **8 bicis** de 026 (14/15) a 555 (1/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1038 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.060 |
| Persistencia 0/1 | 0.237 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
