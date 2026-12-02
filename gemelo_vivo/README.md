# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 12:10 (hora de Ciudad de México).

## Último pronóstico: 02/12 12:10 a 13:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 0 / 1 | 1.00 | 0.98 | 0-1 |
| 270 De la República-Ponciano Arr | 0 / 25 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 1.00 | 0.00 | 0-1 |
| 010 Reforma - Ramírez | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 119 Turín-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 2 / 26 | 0.91 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.90 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (20/21) a 010 (0/23)
2. Llevar **15 bicis** de 117 (25/29) a 270 (0/25)
3. Llevar **11 bicis** de 114 (15/19) a 555 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1105 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
