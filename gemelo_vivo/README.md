# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 12:46 (hora de Ciudad de México).

## Último pronóstico: 25/12 12:46 a 13:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · lluvia 0.1 mm/h · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.80** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.78 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.66 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.66 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.28 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 4 / 28 | 0.27 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.17 | 10-15 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.14 | 9-14 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.12 | 0.00 | 1-5 |
| 555 Ribera de San Cosme - Insurg | 29 / 34 | 0.00 | 0.07 | 25-32 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (12/15) a 041 (1/30)
2. Llevar **5 bicis** de 086 (12/15) a 048 (0/10)
3. Llevar **7 bicis** de 555 (29/34) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2738 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
