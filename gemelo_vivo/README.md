# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 12:25 (hora de Ciudad de México).

## Último pronóstico: 16/12 12:25 a 13:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 11 | 0.96 | 0.02 | 0-7 |
| 115 Roma-Dinamarca | 24 / 25 | 0.00 | 0.76 | 17-25 |
| 114 Lucerna-Abraham González | 18 / 20 | 0.00 | 0.76 | 16-20 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.69 | 10-18 |
| 117 Londres-Nápoles | 27 / 30 | 0.00 | 0.56 | 22-30 |
| 010 Reforma - Ramírez | 4 / 22 | 0.55 | 0.00 | 0-8 |
| 113 General Prim-Versalles | 3 / 10 | 0.09 | 0.46 | 3-10 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 098 (31/31) a 041 (0/26)
2. Llevar **11 bicis** de 114 (18/20) a 256 (0/19)
3. Llevar **9 bicis** de 115 (24/25) a 010 (4/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2095 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
