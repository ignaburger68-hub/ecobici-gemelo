# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 15:22 (hora de Ciudad de México).

## Último pronóstico: 18/12 15:21 a 16:21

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
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.97 | 9-17 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.86 | 21-28 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.80 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.72 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.71 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 4 / 23 | 0.68 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 10 | 0.02 | 0.56 | 4-10 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.43 | 0.00 | 1-12 |
| 010 Reforma - Ramírez | 5 / 22 | 0.43 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 6 / 13 | 0.38 | 0.02 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 117 (28/29) a 115 (4/23)
2. Llevar **7 bicis** de 118 (18/18) a 256 (1/23)
3. Llevar **7 bicis** de 029 (19/30) a 085 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2251 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
