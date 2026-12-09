# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 15:19 (hora de Ciudad de México).

## Último pronóstico: 09/12 15:19 a 16:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.99 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 10 / 10 | 0.05 | 0.99 | 3-10 |
| 010 Reforma - Ramírez | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.86 | 19-23 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.82 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.78 | 11-19 |
| 119 Turín-Abraham González | 15 / 16 | 0.01 | 0.74 | 6-16 |
| 263 Sadi Carnot - Gómez Farias | 2 / 27 | 0.74 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 9 | 0.73 | 0.07 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (22/23) a 010 (0/21)
2. Llevar **6 bicis** de 086 (10/10) a 012 (0/12)
3. Llevar **8 bicis** de 260 (18/19) a 112 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1621 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.082 |
| Persistencia 0/1 | 0.210 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
