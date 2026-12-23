# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 12:57 (hora de Ciudad de México).

## Último pronóstico: 23/12 12:57 a 13:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.0 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.99 | 16-22 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.86 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.85 | 6-11 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.62 | 0.00 | 0-8 |
| 555 Ribera de San Cosme - Insurg | 5 / 32 | 0.60 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.59 | 22-30 |
| 008 Reforma - General Prim | 3 / 16 | 0.54 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.51 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.49 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (15/15) a 256 (1/23)
2. Llevar **13 bicis** de 114 (22/22) a 555 (5/32)
3. Llevar **6 bicis** de 048 (10/11) a 008 (3/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2597 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
