# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 15:02 (hora de Ciudad de México).

## Último pronóstico: 03/12 15:02 a 16:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 3 / 3 | 0.89 | 1.00 | 0-3 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.97 | 11-15 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.97 | 26-30 |
| 003 Reforma - Insurgentes | 28 / 28 | 0.00 | 0.96 | 20-27 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.01 | 0.96 | 8-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.95 | 0.00 | 1-9 |
| 048 Independencia - Azueta | 0 / 9 | 0.94 | 0.14 | 0-8 |
| 119 Turín-Abraham González | 24 / 25 | 0.00 | 0.94 | 16-24 |
| 008 Reforma - General Prim | 14 / 14 | 0.01 | 0.93 | 6-13 |
| 117 Londres-Nápoles | 25 / 26 | 0.00 | 0.83 | 19-26 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (14/15) a 256 (0/20)
2. Llevar **14 bicis** de 029 (30/30) a 259 (1/24)
3. Llevar **8 bicis** de 119 (24/25) a 118 (4/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1188 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.041 |
| Sin resincronizar | 0.228 | 0.089 |
| Persistencia | 0.233 | 0.071 |
| Persistencia 0/1 | 0.233 | 0.071 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
