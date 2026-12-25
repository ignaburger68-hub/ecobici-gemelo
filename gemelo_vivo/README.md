# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 14:26 (hora de Ciudad de México).

## Último pronóstico: 25/12 14:26 a 15:26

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
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 31-34 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.78 | 16-20 |
| 107-108 Tolsa-Balderas | 1 / 55 | 0.76 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.72 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 14 | 0.68 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.59 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.53 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 9 | 0.49 | 0.02 | 0-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.19 | 9-15 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (34/34) a 114 (0/23)
2. Llevar **11 bicis** de 260 (19/20) a 107-108 (1/55)
3. Llevar **6 bicis** de 012 (12/15) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2745 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
