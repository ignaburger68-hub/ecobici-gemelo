# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 14:23 (hora de Ciudad de México).

## Último pronóstico: 08/12 14:23 a 15:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.91 | 15-20 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.89 | 8-13 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.82 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.82 | 0.00 | 1-10 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.78 | 7-13 |
| 107-108 Tolsa-Balderas | 1 / 57 | 0.76 | 0.00 | 2-12 |
| 119 Turín-Abraham González | 18 / 22 | 0.00 | 0.76 | 16-22 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.73 | 14-20 |
| 026 Reforma - Versalles | 9 / 12 | 0.00 | 0.66 | 6-12 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (19/20) a 041 (1/31)
2. Llevar **13 bicis** de 119 (18/22) a 263 (1/29)
3. Llevar **11 bicis** de 260 (16/20) a 107-108 (1/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1545 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.213 | 0.080 |
| Persistencia 0/1 | 0.213 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
