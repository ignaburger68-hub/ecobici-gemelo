# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 20:51 (hora de Ciudad de México).

## Último pronóstico: 18/12 20:50 a 21:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.7 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 115 Roma-Dinamarca | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.99 | 24-27 |
| 008 Reforma - General Prim | 0 / 15 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 18 / 18 | 0.00 | 0.98 | 14-18 |
| 041 Reforma - Av. de la Repúblic | 30 / 30 | 0.00 | 0.96 | 24-30 |
| 031 Hamburgo - Insurgentes | 31 / 31 | 0.00 | 0.92 | 20-30 |
| 029 Reforma - Bucareli | 28 / 29 | 0.00 | 0.87 | 23-29 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.78 | 0.00 | 1-11 |
| 010 Reforma - Ramírez | 3 / 22 | 0.73 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (28/29) a 115 (0/22)
2. Llevar **7 bicis** de 048 (10/10) a 010 (3/22)
3. Llevar **10 bicis** de 098 (27/27) a 008 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2274 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
