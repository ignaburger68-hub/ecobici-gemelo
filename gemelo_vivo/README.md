# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 14:12 (hora de Ciudad de México).

## Último pronóstico: 25/12 14:12 a 15:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.3 °C** · lluvia 0.1 mm/h · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.69** y las **devoluciones por 0.76** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 32-34 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.66 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.63 | 16-20 |
| 026 Reforma - Versalles | 2 / 14 | 0.32 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.22 | 10-15 |
| 048 Independencia - Azueta | 2 / 9 | 0.18 | 0.05 | 1-7 |
| 107-108 Tolsa-Balderas | 3 / 55 | 0.16 | 0.00 | 1-6 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.15 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (34/34) a 114 (0/23)
2. Llevar **6 bicis** de 260 (18/20) a 085 (0/13)
3. Llevar **6 bicis** de 012 (12/15) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2744 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
