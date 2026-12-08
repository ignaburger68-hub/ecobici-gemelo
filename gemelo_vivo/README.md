# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 12:57 (hora de Ciudad de México).

## Último pronóstico: 08/12 12:57 a 13:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 1.00 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.84 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.75 | 0.01 | 0-7 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.75 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.70 | 9-16 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 24 | 0.65 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.64 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 3 / 13 | 0.63 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (20/23) a 041 (0/31)
2. Llevar **9 bicis** de 116 (18/20) a 256 (0/20)
3. Llevar **6 bicis** de 113 (10/13) a 270 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1539 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
