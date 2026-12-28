# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 12:13 (hora de Ciudad de México).

## Último pronóstico: 28/12 12:13 a 13:13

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
| 008 Reforma - General Prim | 0 / 15 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.81 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 28 | 0.75 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.75 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.55 | 21-28 |
| 003 Reforma - Insurgentes | 2 / 28 | 0.50 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 26 | 0.45 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.35 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 4 / 12 | 0.32 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 098 (29/30) a 086 (0/16)
2. Llevar **7 bicis** de 118 (17/19) a 008 (0/15)
3. Llevar **10 bicis** de 107-108 (24/58) a 256 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2949 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
