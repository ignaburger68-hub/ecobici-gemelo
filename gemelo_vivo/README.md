# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 13:18 (hora de Ciudad de México).

## Último pronóstico: 11/12 13:18 a 14:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.97 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.97 | 13-19 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.92 | 14-19 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.88 | 8-12 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.75 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 23 / 25 | 0.00 | 0.66 | 19-25 |
| 008 Reforma - General Prim | 13 / 15 | 0.00 | 0.55 | 9-15 |
| 115 Roma-Dinamarca | 21 / 24 | 0.00 | 0.51 | 16-24 |
| 029 Reforma - Bucareli | 3 / 29 | 0.47 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (15/15) a 041 (0/29)
2. Llevar **11 bicis** de 116 (18/19) a 020 (1/22)
3. Llevar **10 bicis** de 118 (19/19) a 029 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1755 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
