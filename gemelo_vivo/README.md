# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 17:18 (hora de Ciudad de México).

## Último pronóstico: 30/12 17:18 a 18:18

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
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 11-16 |
| 555 Ribera de San Cosme - Insurg | 30 / 31 | 0.00 | 0.97 | 25-31 |
| 115 Roma-Dinamarca | 1 / 23 | 0.87 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.68 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.67 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.63 | 15-22 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.57 | 0.00 | 0-10 |
| 010 Reforma - Ramírez | 4 / 26 | 0.52 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 3 / 15 | 0.50 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.49 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (30/31) a 115 (1/23)
2. Llevar **11 bicis** de 086 (16/16) a 041 (2/27)
3. Llevar **10 bicis** de 114 (22/23) a 010 (4/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3113 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
