# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 21:36 (hora de Ciudad de México).

## Último pronóstico: 30/12 21:36 a 22:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.96 | 17-23 |
| 256 Gómez Farías-Sadi Carnot | 21 / 22 | 0.00 | 0.69 | 17-22 |
| 010 Reforma - Ramírez | 2 / 26 | 0.69 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.66 | 6-10 |
| 020 Reforma- Río Támesis | 21 / 22 | 0.00 | 0.63 | 17-22 |
| 263 Sadi Carnot - Gómez Farias | 26 / 27 | 0.00 | 0.55 | 22-27 |
| 116 Londres-Roma | 17 / 21 | 0.00 | 0.39 | 15-21 |
| 026 Reforma - Versalles | 3 / 14 | 0.32 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (17/17) a 010 (2/26)
2. Llevar **7 bicis** de 256 (21/22) a 026 (3/14)
3. Llevar **8 bicis** de 115 (23/23) a 031 (8/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3131 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
