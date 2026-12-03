# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 07:24 (hora de Ciudad de México).

## Último pronóstico: 03/12 07:24 a 08:24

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
| 086 Sullivan-Insurgentes | 1 / 8 | 0.98 | 0.05 | 0-6 |
| 112 Av. Morelos-Abraham González | 19 / 19 | 0.00 | 0.98 | 12-19 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.97 | 0.13 | 0-4 |
| 010 Reforma - Ramírez | 24 / 24 | 0.01 | 0.91 | 9-22 |
| 115 Roma-Dinamarca | 18 / 22 | 0.00 | 0.88 | 20-22 |
| 114 Lucerna-Abraham González | 1 / 21 | 0.86 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 4 / 18 | 0.86 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 16 / 18 | 0.00 | 0.82 | 11-18 |
| 012 Río Lerma - Villalongín | 9 / 10 | 0.10 | 0.76 | 2-9 |
| 116 Londres-Roma | 1 / 21 | 0.75 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 115 (18/22) a 256 (4/18)
2. Llevar **7 bicis** de 020 (16/18) a 086 (1/8)
3. Llevar **12 bicis** de 112 (19/19) a 555 (8/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1156 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
