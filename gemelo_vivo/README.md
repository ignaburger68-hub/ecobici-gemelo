# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 19:38 (hora de Ciudad de México).

## Último pronóstico: 07/12 19:38 a 20:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.76** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.95 | 17-28 |
| 048 Independencia - Azueta | 9 / 9 | 0.04 | 0.94 | 4-9 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.91 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 1 / 16 | 0.86 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 15 / 18 | 0.00 | 0.84 | 14-18 |
| 555 Ribera de San Cosme - Insurg | 30 / 32 | 0.00 | 0.81 | 25-32 |
| 117 Londres-Nápoles | 2 / 28 | 0.75 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.62 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 11 | 0.59 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 4 / 24 | 0.57 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (30/32) a 114 (1/19)
2. Llevar **11 bicis** de 260 (15/18) a 117 (2/28)
3. Llevar **8 bicis** de 029 (29/29) a 112 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1495 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
