# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 13:32 (hora de Ciudad de México).

## Último pronóstico: 11/12 13:32 a 14:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.96 | 15-19 |
| 010 Reforma - Ramírez | 25 / 27 | 0.00 | 0.83 | 22-27 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.78 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.67 | 9-15 |
| 098 Emilio Dondé-Av. Balderas | 26 / 30 | 0.00 | 0.67 | 23-30 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.57 | 11-16 |
| 048 Independencia - Azueta | 3 / 8 | 0.53 | 0.25 | 0-7 |
| 026 Reforma - Versalles | 9 / 13 | 0.00 | 0.48 | 7-13 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (19/19) a 041 (0/29)
2. Llevar **12 bicis** de 010 (25/27) a 020 (1/22)
3. Llevar **11 bicis** de 118 (19/19) a 029 (4/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1756 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
