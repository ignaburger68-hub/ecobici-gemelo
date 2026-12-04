# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 15:46 (hora de Ciudad de México).

## Último pronóstico: 04/12 15:46 a 16:46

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
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.99 | 11-17 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 11-19 |
| 116 Londres-Roma | 17 / 17 | 0.01 | 0.95 | 7-17 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.84 | 26-30 |
| 555 Ribera de San Cosme - Insurg | 2 / 29 | 0.82 | 0.00 | 0-11 |
| 031 Hamburgo - Insurgentes | 29 / 30 | 0.00 | 0.81 | 21-30 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.79 | 0.00 | 1-9 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.79 | 0.01 | 0-7 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.77 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 8 | 0.22 | 0.70 | 1-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (19/19) a 555 (2/29)
2. Llevar **11 bicis** de 114 (17/17) a 041 (2/28)
3. Llevar **13 bicis** de 031 (29/30) a 270 (6/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1263 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
