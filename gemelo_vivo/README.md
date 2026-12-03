# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 13:21 (hora de Ciudad de México).

## Último pronóstico: 03/12 13:21 a 14:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 13 / 13 | 0.00 | 0.98 | 8-13 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.01 | 0.96 | 5-13 |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.40 | 0.96 | 0-7 |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.96 | 22-29 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.89 | 14-18 |
| 555 Ribera de San Cosme - Insurg | 1 / 30 | 0.88 | 0.00 | 0-8 |
| 116 Londres-Roma | 16 / 17 | 0.00 | 0.86 | 11-17 |
| 003 Reforma - Insurgentes | 26 / 28 | 0.00 | 0.85 | 20-28 |
| 114 Lucerna-Abraham González | 18 / 19 | 0.00 | 0.81 | 14-19 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.78 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 003 (26/28) a 555 (1/30)
2. Llevar **8 bicis** de 020 (17/18) a 086 (2/16)
3. Llevar **9 bicis** de 116 (16/17) a 256 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1181 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.229 | 0.088 |
| Persistencia | 0.234 | 0.070 |
| Persistencia 0/1 | 0.234 | 0.070 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
