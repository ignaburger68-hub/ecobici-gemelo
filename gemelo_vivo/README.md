# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 13:29 (hora de Ciudad de México).

## Último pronóstico: 25/12 13:29 a 14:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · lluvia 0.1 mm/h · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.69** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 33 / 34 | 0.00 | 0.74 | 29-34 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.70 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.53 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 9 | 0.43 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.30 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 3 / 28 | 0.16 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.14 | 0.00 | 1-5 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.06 | 8-13 |
| 117 Londres-Nápoles | 5 / 29 | 0.05 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 555 (33/34) a 114 (0/23)
2. Llevar **7 bicis** de 003 (19/25) a 085 (1/13)
3. Llevar **5 bicis** de 012 (11/15) a 041 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2741 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
