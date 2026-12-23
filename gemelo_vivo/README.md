# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 20:33 (hora de Ciudad de México).

## Último pronóstico: 22/12 20:33 a 21:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.96 | 8-16 |
| 010 Reforma - Ramírez | 1 / 22 | 0.93 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 17 | 0.74 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 19 / 20 | 0.00 | 0.62 | 11-19 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.55 | 15-21 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.39 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 4 / 14 | 0.35 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.28 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 5 / 9 | 0.04 | 0.26 | 2-8 |
| 119 Turín-Abraham González | 23 / 26 | 0.00 | 0.20 | 15-24 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (17/21) a 010 (1/22)
2. Llevar **7 bicis** de 086 (17/17) a 118 (1/17)
3. Llevar **6 bicis** de 256 (19/20) a 114 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2557 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.187 | 0.108 |
| Persistencia | 0.183 | 0.096 |
| Persistencia 0/1 | 0.183 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
