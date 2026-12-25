# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 13:58 (hora de Ciudad de México).

## Último pronóstico: 25/12 13:58 a 14:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · lluvia 0.1 mm/h · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.69** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.99 | 31-34 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.61 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.54 | 16-20 |
| 048 Independencia - Azueta | 2 / 9 | 0.32 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.24 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.19 | 0.00 | 1-5 |
| 012 Río Lerma - Villalongín | 11 / 14 | 0.00 | 0.16 | 8-13 |
| 098 Emilio Dondé-Av. Balderas | 3 / 28 | 0.13 | 0.00 | 1-6 |
| 003 Reforma - Insurgentes | 21 / 25 | 0.00 | 0.13 | 19-24 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (34/34) a 114 (0/23)
2. Llevar **5 bicis** de 260 (18/20) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2743 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.173 | 0.093 |
| Persistencia 0/1 | 0.173 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
