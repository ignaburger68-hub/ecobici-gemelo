# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 15:07 (hora de Ciudad de México).

## Último pronóstico: 18/12 15:07 a 16:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 10 | 0.04 | 0.96 | 4-10 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.92 | 24-29 |
| 115 Roma-Dinamarca | 3 / 23 | 0.89 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.79 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.69 | 9-18 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.69 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.65 | 0.00 | 1-9 |
| 270 De la República-Ponciano Arr | 4 / 30 | 0.61 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.53 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 117 (28/29) a 115 (3/23)
2. Llevar **6 bicis** de 048 (10/10) a 085 (0/12)
3. Llevar **7 bicis** de 118 (17/18) a 270 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2250 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.106 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
