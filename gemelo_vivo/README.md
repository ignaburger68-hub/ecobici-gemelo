# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 12:43 (hora de Ciudad de México).

## Último pronóstico: 08/12 12:43 a 13:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.97 | 15-21 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.97 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.87 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.01 | 0.87 | 5-15 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.75 | 0.01 | 0-7 |
| 113 General Prim-Versalles | 10 / 12 | 0.00 | 0.73 | 7-12 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (21/21) a 270 (1/31)
2. Llevar **7 bicis** de 113 (10/12) a 256 (0/20)
3. Llevar **12 bicis** de 114 (20/23) a 041 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1538 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.214 | 0.080 |
| Persistencia 0/1 | 0.214 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
