# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 09:08 (hora de Ciudad de México).

## Último pronóstico: 08/12 09:07 a 10:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 1.00 | 13-16 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 11-14 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 1.00 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.99 | 24-26 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 16-18 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.99 | 32-35 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.96 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.93 | 11-15 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.90 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.90 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 115 (25/26) a 270 (1/31)
2. Llevar **13 bicis** de 113 (14/14) a 256 (1/19)
3. Llevar **20 bicis** de 031 (35/35) a 041 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1523 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
