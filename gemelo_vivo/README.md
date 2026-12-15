# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 09:34 (hora de Ciudad de México).

## Último pronóstico: 15/12 09:34 a 10:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 1.00 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 26 / 26 | 0.00 | 0.99 | 22-26 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.98 | 14-20 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.92 | 12-15 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.88 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 0 / 34 | 0.88 | 0.00 | 1-12 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 27 | 0.86 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 115 (26/26) a 041 (0/29)
2. Llevar **10 bicis** de 113 (14/15) a 256 (0/22)
3. Llevar **9 bicis** de 026 (14/14) a 270 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2012 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
