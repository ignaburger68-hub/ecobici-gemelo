# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 15:39 (hora de Ciudad de México).

## Último pronóstico: 19/12 15:38 a 16:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 9-15 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 6-11 |
| 107-108 Tolsa-Balderas | 0 / 57 | 0.95 | 0.00 | 0-8 |
| 119 Turín-Abraham González | 28 / 29 | 0.00 | 0.92 | 25-29 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.83 | 24-27 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.73 | 10-15 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.64 | 25-31 |
| 031 Hamburgo - Insurgentes | 32 / 36 | 0.00 | 0.53 | 27-36 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 119 (28/29) a 107-108 (0/57)
2. Llevar **10 bicis** de 118 (18/18) a 112 (3/23)
3. Llevar **9 bicis** de 114 (21/21) a 008 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2324 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
