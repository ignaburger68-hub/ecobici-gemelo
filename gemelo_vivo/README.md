# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 11:13 (hora de Ciudad de México).

## Último pronóstico: 02/12 11:13 a 12:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 1 / 1 | 0.99 | 1.00 | 0-1 |
| 270 De la República-Ponciano Arr | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 0 / 31 | 0.97 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 0 / 26 | 0.97 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 23 | 0.96 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 9 | 0.86 | 0.01 | 0-4 |
| 119 Turín-Abraham González | 1 / 19 | 0.84 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (26/29) a 555 (0/26)
2. Llevar **9 bicis** de 118 (14/18) a 041 (0/29)
3. Llevar **7 bicis** de 113 (11/13) a 270 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1101 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
