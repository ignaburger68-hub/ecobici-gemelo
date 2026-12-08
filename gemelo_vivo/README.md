# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 18:27 (hora de Ciudad de México).

## Último pronóstico: 07/12 18:27 a 19:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 15 | 1.00 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.98 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 15 / 19 | 0.00 | 0.97 | 15-19 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.93 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.01 | 0.90 | 8-17 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.80 | 13-21 |
| 048 Independencia - Azueta | 7 / 9 | 0.04 | 0.79 | 5-9 |
| 031 Hamburgo - Insurgentes | 8 / 31 | 0.60 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (15/19) a 115 (0/22)
2. Llevar **13 bicis** de 555 (16/32) a 114 (1/19)
3. Llevar **11 bicis** de 116 (21/22) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1490 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.218 | 0.079 |
| Persistencia 0/1 | 0.218 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
