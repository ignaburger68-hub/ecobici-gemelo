# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 11:28 (hora de Ciudad de México).

## Último pronóstico: 16/12 11:28 a 12:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 1.00 | 28-31 |
| 114 Lucerna-Abraham González | 19 / 20 | 0.00 | 0.96 | 18-20 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.77 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.71 | 0.01 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.69 | 25-33 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.67 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.59 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 16 | 0.54 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.49 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (30/30) a 041 (1/27)
2. Llevar **14 bicis** de 114 (19/20) a 003 (2/30)
3. Llevar **6 bicis** de 098 (31/31) a 086 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2091 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
