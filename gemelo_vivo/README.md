# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 15:32 (hora de Ciudad de México).

## Último pronóstico: 04/12 15:32 a 16:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.99 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.90 | 11-17 |
| 031 Hamburgo - Insurgentes | 29 / 30 | 0.00 | 0.90 | 22-30 |
| 112 Av. Morelos-Abraham González | 19 / 20 | 0.00 | 0.88 | 16-20 |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.77 | 11-19 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.72 | 25-30 |
| 263 Sadi Carnot - Gómez Farias | 3 / 26 | 0.68 | 0.00 | 1-7 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.01 | 0.68 | 8-15 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.67 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (29/30) a 259 (0/24)
2. Llevar **8 bicis** de 112 (19/20) a 012 (0/13)
3. Llevar **10 bicis** de 114 (16/17) a 041 (3/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1262 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.094 |
| Persistencia | 0.222 | 0.078 |
| Persistencia 0/1 | 0.222 | 0.078 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
