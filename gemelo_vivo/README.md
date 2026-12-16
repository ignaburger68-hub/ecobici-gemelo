# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 06:13 (hora de Ciudad de México).

## Último pronóstico: 16/12 06:13 a 07:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 1.00 | 11-13 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 1.00 | 12-13 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 8-11 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.98 | 26-29 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 1-8 |
| 115 Roma-Dinamarca | 0 / 25 | 0.97 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 0 / 34 | 0.97 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 9 / 11 | 0.00 | 0.65 | 7-11 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.56 | 26-30 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 026 (13/13) a 031 (0/34)
2. Llevar **9 bicis** de 012 (13/13) a 008 (0/17)
3. Llevar **5 bicis** de 085 (9/11) a 115 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2072 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
