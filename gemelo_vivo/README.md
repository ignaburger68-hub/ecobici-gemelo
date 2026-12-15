# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 22:08 (hora de Ciudad de México).

## Último pronóstico: 14/12 22:08 a 23:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 555 Ribera de San Cosme - Insurg | 35 / 35 | 0.00 | 1.00 | 32-35 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 1.00 | 13-15 |
| 041 Reforma - Av. de la Repúblic | 30 / 30 | 0.00 | 0.99 | 28-30 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.99 | 27-29 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (35/35) a 117 (6/31)
2. Llevar **13 bicis** de 086 (15/15) a 119 (4/28)
3. Llevar **16 bicis** de 256 (21/21) a 031 (8/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1994 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.200 | 0.099 |
| Persistencia | 0.200 | 0.090 |
| Persistencia 0/1 | 0.200 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
