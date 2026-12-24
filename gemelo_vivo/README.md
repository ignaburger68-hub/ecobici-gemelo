# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 11:21 (hora de Ciudad de México).

## Último pronóstico: 24/12 11:21 a 12:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.93 | 25-32 |
| 116 Londres-Roma | 1 / 23 | 0.71 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 26 | 0.62 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.49 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.42 | 9-15 |
| 119 Turín-Abraham González | 3 / 29 | 0.37 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 4 / 15 | 0.22 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.18 | 0.00 | 1-6 |
| 260 Av. Juárez-Balderas | 4 / 20 | 0.16 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 8 / 11 | 0.03 | 0.14 | 3-9 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (32/32) a 010 (3/26)
2. Llevar **6 bicis** de 012 (13/15) a 116 (1/23)
3. Llevar **7 bicis** de 259 (22/27) a 256 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2661 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.107 |
| Persistencia | 0.178 | 0.095 |
| Persistencia 0/1 | 0.178 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
