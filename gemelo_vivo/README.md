# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 14:15 (hora de Ciudad de México).

## Último pronóstico: 11/12 14:15 a 15:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 11-19 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.94 | 18-23 |
| 270 De la República-Ponciano Arr | 1 / 33 | 0.74 | 0.00 | 0-9 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.64 | 0.00 | 1-10 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.64 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 15 | 0.01 | 0.46 | 6-14 |
| 115 Roma-Dinamarca | 23 / 25 | 0.00 | 0.42 | 13-24 |
| 026 Reforma - Versalles | 10 / 15 | 0.01 | 0.38 | 6-14 |
| 048 Independencia - Azueta | 9 / 11 | 0.20 | 0.29 | 1-10 |
| 012 Río Lerma - Villalongín | 4 / 15 | 0.28 | 0.02 | 0-9 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 116 (22/23) a 270 (1/33)
2. Llevar **7 bicis** de 118 (19/19) a 085 (2/15)
3. Llevar **8 bicis** de 115 (23/25) a 041 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1759 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.204 | 0.096 |
| Persistencia | 0.203 | 0.088 |
| Persistencia 0/1 | 0.203 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
