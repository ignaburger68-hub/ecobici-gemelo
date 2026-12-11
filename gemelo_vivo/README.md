# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 13:47 (hora de Ciudad de México).

## Último pronóstico: 11/12 13:47 a 14:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.74** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.99 | 14-19 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 25 / 27 | 0.00 | 0.84 | 19-27 |
| 115 Roma-Dinamarca | 24 / 25 | 0.00 | 0.82 | 17-25 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.78 | 13-19 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.70 | 0.00 | 1-10 |
| 048 Independencia - Azueta | 5 / 8 | 0.30 | 0.48 | 0-7 |
| 029 Reforma - Bucareli | 2 / 31 | 0.47 | 0.00 | 2-13 |
| 114 Lucerna-Abraham González | 18 / 21 | 0.00 | 0.46 | 14-21 |
| 026 Reforma - Versalles | 9 / 13 | 0.01 | 0.43 | 7-13 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (19/19) a 041 (0/29)
2. Llevar **14 bicis** de 010 (25/27) a 270 (1/31)
3. Llevar **10 bicis** de 118 (17/19) a 029 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1757 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.205 | 0.096 |
| Persistencia | 0.203 | 0.088 |
| Persistencia 0/1 | 0.203 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
