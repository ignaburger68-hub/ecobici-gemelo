# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 19:43 (hora de Ciudad de México).

## Último pronóstico: 11/12 19:43 a 20:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.90 | 28-34 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.82 | 4-9 |
| 263 Sadi Carnot - Gómez Farias | 27 / 29 | 0.00 | 0.80 | 27-29 |
| 026 Reforma - Versalles | 1 / 14 | 0.79 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 11 / 13 | 0.03 | 0.69 | 5-13 |
| 115 Roma-Dinamarca | 2 / 22 | 0.61 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.57 | 22-27 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.52 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (30/30) a 020 (0/22)
2. Llevar **8 bicis** de 029 (33/34) a 026 (1/14)
3. Llevar **11 bicis** de 555 (22/31) a 115 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1782 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
