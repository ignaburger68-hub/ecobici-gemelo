# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 17:04 (hora de Ciudad de México).

## Último pronóstico: 30/12 17:04 a 18:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.98 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 1 / 23 | 0.93 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.79 | 10-16 |
| 555 Ribera de San Cosme - Insurg | 23 / 31 | 0.00 | 0.53 | 21-31 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.51 | 0.00 | 2-14 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.50 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 3 / 15 | 0.42 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 8 / 11 | 0.02 | 0.41 | 4-11 |
| 010 Reforma - Ramírez | 7 / 27 | 0.40 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (12/16) a 041 (0/27)
2. Llevar **14 bicis** de 555 (23/31) a 115 (1/23)
3. Llevar **10 bicis** de 031 (27/35) a 256 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3112 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
