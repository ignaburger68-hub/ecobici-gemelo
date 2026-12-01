# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 16:25 (hora de Ciudad de México).

## Último pronóstico: 01/12 16:24 a 17:24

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
| 270 De la República-Ponciano Arr | 0 / 29 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.97 | 9-16 |
| 115 Roma-Dinamarca | 2 / 24 | 0.93 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 26 | 0.91 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 24 | 0.88 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 2 / 14 | 0.81 | 0.02 | 0-9 |
| 555 Ribera de San Cosme - Insurg | 4 / 30 | 0.68 | 0.00 | 0-9 |
| 008 Reforma - General Prim | 1 / 13 | 0.66 | 0.03 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 23 | 0.59 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.56 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (16/16) a 115 (2/24)
2. Llevar **12 bicis** de 029 (18/30) a 010 (2/24)
3. Llevar **9 bicis** de 114 (15/20) a 270 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1052 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
