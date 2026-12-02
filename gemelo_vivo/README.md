# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 13:23 (hora de Ciudad de México).

## Último pronóstico: 02/12 13:22 a 14:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 23 | 1.00 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 1.00 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 0 / 31 | 1.00 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 10 | 1.00 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.99 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 25 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 0 / 9 | 0.97 | 0.01 | 0-4 |
| 107-108 Tolsa-Balderas | 3 / 4 | 0.96 | 0.54 | 0-2 |
| 003 Reforma - Insurgentes | 0 / 27 | 0.96 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 114 (15/18) a 041 (0/28)
2. Llevar **10 bicis** de 117 (19/29) a 031 (0/31)
3. Llevar **6 bicis** de 113 (11/14) a 010 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1110 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.238 | 0.083 |
| Persistencia | 0.241 | 0.060 |
| Persistencia 0/1 | 0.241 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
