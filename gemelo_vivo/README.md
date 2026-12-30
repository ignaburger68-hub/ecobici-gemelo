# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 19:41 (hora de Ciudad de México).

## Último pronóstico: 29/12 19:41 a 20:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 6-10 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.92 | 17-20 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.87 | 12-15 |
| 259 Tómas Alva Edison-Ponciano A | 20 / 22 | 0.00 | 0.69 | 17-22 |
| 031 Hamburgo - Insurgentes | 32 / 36 | 0.00 | 0.67 | 29-36 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.66 | 14-19 |
| 008 Reforma - General Prim | 2 / 16 | 0.55 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 4 / 23 | 0.31 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 5 / 26 | 0.28 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 18 / 28 | 0.00 | 0.23 | 17-27 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (19/20) a 010 (5/26)
2. Llevar **9 bicis** de 086 (12/15) a 008 (2/16)
3. Llevar **7 bicis** de 048 (10/10) a 114 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3052 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
