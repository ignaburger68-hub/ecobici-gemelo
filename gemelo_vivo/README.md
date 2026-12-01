# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 15:56 (hora de Ciudad de México).

## Último pronóstico: 01/12 15:56 a 16:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.0 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 0 / 29 | 0.98 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.98 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 1 / 13 | 0.95 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 25 | 0.95 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.86 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.78 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.70 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (17/30) a 555 (0/29)
2. Llevar **9 bicis** de 114 (13/20) a 118 (1/13)
3. Llevar **9 bicis** de 116 (15/20) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1050 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.081 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
