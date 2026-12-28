# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 14:09 (hora de Ciudad de México).

## Último pronóstico: 28/12 14:09 a 15:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.98 | 13-19 |
| 270 De la República-Ponciano Arr | 0 / 28 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 25 | 0.94 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.83 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 25 | 0.81 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.69 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.66 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 16 | 0.62 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.56 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (19/19) a 041 (1/25)
2. Llevar **10 bicis** de 260 (18/20) a 010 (2/25)
3. Llevar **6 bicis** de 113 (13/14) a 270 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2957 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
