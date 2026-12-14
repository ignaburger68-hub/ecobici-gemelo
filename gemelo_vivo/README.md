# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 11:23 (hora de Ciudad de México).

## Último pronóstico: 14/12 11:23 a 12:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.98 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.97 | 6-13 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.97 | 0.00 | 0-5 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.97 | 18-22 |
| 010 Reforma - Ramírez | 1 / 23 | 0.82 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.79 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.75 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (22/22) a 259 (0/26)
2. Llevar **10 bicis** de 113 (15/15) a 270 (0/31)
3. Llevar **11 bicis** de 098 (30/30) a 010 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1949 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
