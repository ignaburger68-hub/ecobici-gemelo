# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 11:35 (hora de Ciudad de México).

## Último pronóstico: 24/12 11:35 a 12:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 33 / 33 | 0.00 | 0.93 | 27-33 |
| 010 Reforma - Ramírez | 2 / 26 | 0.71 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.66 | 11-15 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.36 | 4-10 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.35 | 9-15 |
| 116 Londres-Roma | 2 / 23 | 0.33 | 0.00 | 1-8 |
| 119 Turín-Abraham González | 3 / 29 | 0.31 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.29 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 4 / 23 | 0.16 | 0.00 | 1-7 |
| 020 Reforma- Río Támesis | 4 / 22 | 0.11 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/15) a 010 (2/26)
2. Llevar **9 bicis** de 270 (33/33) a 119 (3/29)
3. Llevar **5 bicis** de 012 (13/15) a 116 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2662 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.107 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
