# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 06:15 (hora de Ciudad de México).

## Último pronóstico: 07/12 06:15 a 07:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 0 / 3 | 0.99 | 0.34 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.70 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 1 / 33 | 0.51 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.49 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 2 / 27 | 0.18 | 0.00 | 2-10 |
| 555 Ribera de San Cosme - Insurg | 16 / 31 | 0.17 | 0.00 | 1-14 |
| 256 Gómez Farías-Sadi Carnot | 8 / 18 | 0.15 | 0.00 | 1-10 |
| 118 Liverpool-Dinamarca | 5 / 17 | 0.00 | 0.14 | 7-17 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 118 (5/17) a 041 (0/27)
2. Llevar **8 bicis** de 450 (17/28) a 086 (2/16)
3. Llevar **7 bicis** de 003 (12/29) a 114 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1441 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
