# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 16:27 (hora de Ciudad de México).

## Último pronóstico: 03/12 16:27 a 17:27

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
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.07 | 0.99 | 3-8 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.97 | 25-28 |
| 029 Reforma - Bucareli | 29 / 30 | 0.00 | 0.95 | 22-30 |
| 008 Reforma - General Prim | 12 / 13 | 0.00 | 0.94 | 7-13 |
| 010 Reforma - Ramírez | 3 / 21 | 0.76 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 14 / 19 | 0.00 | 0.73 | 14-19 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.01 | 0.70 | 5-12 |
| 119 Turín-Abraham González | 19 / 23 | 0.00 | 0.67 | 14-23 |
| 020 Reforma- Río Támesis | 15 / 18 | 0.00 | 0.66 | 9-18 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (16/16) a 010 (3/21)
2. Llevar **17 bicis** de 029 (29/30) a 255 (1/32)
3. Llevar **13 bicis** de 098 (27/28) a 263 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1194 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.105 | 0.041 |
| Sin resincronizar | 0.227 | 0.089 |
| Persistencia | 0.232 | 0.072 |
| Persistencia 0/1 | 0.232 | 0.072 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
