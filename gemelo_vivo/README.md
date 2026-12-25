# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 14:40 (hora de Ciudad de México).

## Último pronóstico: 25/12 14:40 a 15:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · lluvia 0.1 mm/h · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.69** y las **devoluciones por 0.76** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.99 | 29-34 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.72 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 14 | 0.70 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.65 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 9 | 0.64 | 0.01 | 0-4 |
| 107-108 Tolsa-Balderas | 2 / 55 | 0.58 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 5 / 14 | 0.12 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (34/34) a 114 (0/23)
2. Llevar **11 bicis** de 260 (20/20) a 041 (0/30)
3. Llevar **6 bicis** de 003 (20/25) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2746 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
