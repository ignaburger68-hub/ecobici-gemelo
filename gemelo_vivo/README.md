# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 17:04 (hora de Ciudad de México).

## Último pronóstico: 10/12 17:04 a 18:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 14 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 10 / 11 | 0.02 | 0.94 | 5-11 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.93 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.92 | 30-34 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.88 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 4 / 20 | 0.78 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 5 / 23 | 0.69 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 3 / 13 | 0.64 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.62 | 0.00 | 1-7 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 26 | 0.43 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 4 / 12 | 0.41 | 0.04 | 1-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (33/34) a 115 (4/20)
2. Llevar **8 bicis** de 086 (10/11) a 012 (1/14)
3. Llevar **9 bicis** de 555 (17/31) a 085 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1700 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.085 |
| Persistencia 0/1 | 0.207 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
