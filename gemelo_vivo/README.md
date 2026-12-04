# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 14:49 (hora de Ciudad de México).

## Último pronóstico: 04/12 14:49 a 15:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.02 | 0.98 | 5-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.97 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 12 / 12 | 0.09 | 0.96 | 2-11 |
| 048 Independencia - Azueta | 1 / 6 | 0.89 | 0.30 | 0-6 |
| 008 Reforma - General Prim | 1 / 14 | 0.87 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.86 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.81 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.71 | 0.00 | 0-10 |
| 031 Hamburgo - Insurgentes | 29 / 31 | 0.00 | 0.70 | 22-31 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.01 | 0.64 | 8-17 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 031 (29/31) a 256 (0/20)
2. Llevar **7 bicis** de 113 (14/14) a 008 (1/14)
3. Llevar **7 bicis** de 086 (10/15) a 263 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1259 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.222 | 0.078 |
| Persistencia 0/1 | 0.222 | 0.078 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
