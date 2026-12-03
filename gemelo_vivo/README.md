# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 07:38 (hora de Ciudad de México).

## Último pronóstico: 03/12 07:38 a 08:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 3 / 25 | 0.97 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 19 / 22 | 0.00 | 0.97 | 20-22 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.97 | 0.18 | 0-4 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.20 | 0.94 | 0-9 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.94 | 12-18 |
| 086 Sullivan-Insurgentes | 2 / 8 | 0.91 | 0.10 | 0-5 |
| 260 Av. Juárez-Balderas | 6 / 14 | 0.76 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 7 / 18 | 0.75 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 23 / 24 | 0.01 | 0.72 | 10-23 |
| 114 Lucerna-Abraham González | 2 / 21 | 0.63 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 115 (19/22) a 555 (3/25)
2. Llevar **10 bicis** de 020 (17/18) a 256 (7/18)
3. Llevar **7 bicis** de 118 (12/18) a 260 (6/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1157 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.234 | 0.087 |
| Persistencia | 0.237 | 0.066 |
| Persistencia 0/1 | 0.237 | 0.066 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
