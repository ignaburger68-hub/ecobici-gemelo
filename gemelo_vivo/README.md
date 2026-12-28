# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 11:58 (hora de Ciudad de México).

## Último pronóstico: 28/12 11:58 a 12:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.98 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.81 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 28 | 0.79 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 16 | 0.75 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.70 | 25-30 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.68 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.65 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 25 | 0.49 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.27 | 11-18 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.26 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 098 (29/30) a 086 (1/17)
2. Llevar **9 bicis** de 118 (17/19) a 041 (2/26)
3. Llevar **12 bicis** de 107-108 (24/58) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2948 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
