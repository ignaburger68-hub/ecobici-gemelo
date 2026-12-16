# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 12:39 (hora de Ciudad de México).

## Último pronóstico: 16/12 12:39 a 13:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.7 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 11 | 0.97 | 0.03 | 0-7 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.97 | 12-18 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.96 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 19 / 20 | 0.00 | 0.90 | 16-20 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.90 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 10 | 0.76 | 0.15 | 1-9 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.74 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 23 | 0.69 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 23 / 25 | 0.00 | 0.54 | 18-25 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (19/20) a 041 (0/26)
2. Llevar **10 bicis** de 118 (18/18) a 256 (1/20)
3. Llevar **11 bicis** de 115 (23/25) a 010 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2096 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
