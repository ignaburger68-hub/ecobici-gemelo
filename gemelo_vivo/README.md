# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 16:13 (hora de Ciudad de México).

## Último pronóstico: 03/12 16:13 a 17:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.99 | 25-30 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.95 | 25-28 |
| 107-108 Tolsa-Balderas | 10 / 10 | 0.13 | 0.93 | 3-10 |
| 008 Reforma - General Prim | 12 / 13 | 0.00 | 0.93 | 10-13 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.93 | 11-16 |
| 020 Reforma- Río Támesis | 16 / 19 | 0.00 | 0.78 | 12-19 |
| 010 Reforma - Ramírez | 2 / 21 | 0.77 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.73 | 8-13 |
| 003 Reforma - Insurgentes | 24 / 26 | 0.00 | 0.72 | 17-26 |
| 119 Turín-Abraham González | 18 / 23 | 0.00 | 0.67 | 15-23 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (30/30) a 010 (2/21)
2. Llevar **10 bicis** de 086 (15/16) a 259 (3/24)
3. Llevar **13 bicis** de 098 (27/28) a 255 (4/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1193 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.041 |
| Sin resincronizar | 0.227 | 0.089 |
| Persistencia | 0.232 | 0.071 |
| Persistencia 0/1 | 0.232 | 0.071 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
