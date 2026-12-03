# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 06:55 (hora de Ciudad de México).

## Último pronóstico: 03/12 06:55 a 07:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 8 | 1.00 | 0.01 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.98 | 0.09 | 0-3 |
| 010 Reforma - Ramírez | 23 / 24 | 0.00 | 0.98 | 17-24 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.98 | 4-9 |
| 114 Lucerna-Abraham González | 1 / 21 | 0.85 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 9 / 10 | 0.01 | 0.83 | 5-10 |
| 112 Av. Morelos-Abraham González | 18 / 19 | 0.00 | 0.81 | 15-19 |
| 003 Reforma - Insurgentes | 25 / 26 | 0.00 | 0.71 | 22-26 |
| 116 Londres-Roma | 1 / 21 | 0.62 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 16 / 18 | 0.00 | 0.55 | 13-18 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 010 (23/24) a 086 (0/8)
2. Llevar **11 bicis** de 112 (18/19) a 555 (12/26)
3. Llevar **5 bicis** de 012 (9/10) a 114 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1154 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.235 | 0.087 |
| Persistencia | 0.238 | 0.066 |
| Persistencia 0/1 | 0.238 | 0.066 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
