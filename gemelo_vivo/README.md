# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 21:08 (hora de Ciudad de México).

## Último pronóstico: 30/12 21:08 a 22:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.0 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.98 | 12-17 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.97 | 15-19 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.96 | 16-23 |
| 256 Gómez Farías-Sadi Carnot | 21 / 22 | 0.00 | 0.58 | 16-22 |
| 048 Independencia - Azueta | 8 / 10 | 0.01 | 0.57 | 5-10 |
| 010 Reforma - Ramírez | 3 / 27 | 0.55 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 26 / 27 | 0.00 | 0.54 | 20-27 |
| 008 Reforma - General Prim | 14 / 15 | 0.00 | 0.53 | 10-15 |
| 026 Reforma - Versalles | 3 / 15 | 0.43 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (17/17) a 010 (3/27)
2. Llevar **7 bicis** de 115 (23/23) a 026 (3/15)
3. Llevar **8 bicis** de 263 (27/27) a 041 (5/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3129 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.090 |
| Persistencia 0/1 | 0.164 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
