# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 09:34 (hora de Ciudad de México).

## Último pronóstico: 16/12 09:34 a 10:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 086 Sullivan-Insurgentes | 0 / 13 | 1.00 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 0 / 30 | 1.00 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 107-108 Tolsa-Balderas | 1 / 57 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.98 | 14-20 |
| 555 Ribera de San Cosme - Insurg | 0 / 34 | 0.92 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.91 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (20/20) a 086 (0/13)
2. Llevar **14 bicis** de 115 (21/25) a 270 (0/30)
3. Llevar **17 bicis** de 255 (28/33) a 107-108 (1/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2083 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
