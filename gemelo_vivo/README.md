# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 14:19 (hora de Ciudad de México).

## Último pronóstico: 02/12 14:19 a 15:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.99 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 27 | 0.98 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.10 | 0.97 | 2-8 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.93 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 0 / 26 | 0.93 | 0.00 | 1-13 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.87 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 12 / 14 | 0.01 | 0.84 | 6-13 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.82 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 11 | 0.72 | 0.06 | 0-8 |
| 008 Reforma - General Prim | 1 / 13 | 0.70 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (12/14) a 256 (0/18)
2. Llevar **10 bicis** de 116 (18/21) a 003 (0/27)
3. Llevar **5 bicis** de 107-108 (8/8) a 041 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1114 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.060 |
| Persistencia 0/1 | 0.241 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
