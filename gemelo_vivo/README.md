# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 15:24 (hora de Ciudad de México).

## Último pronóstico: 19/12 15:24 a 16:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 107-108 Tolsa-Balderas | 0 / 58 | 0.95 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.87 | 14-18 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.84 | 12-18 |
| 119 Turín-Abraham González | 27 / 29 | 0.00 | 0.83 | 25-29 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.82 | 23-27 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.78 | 6-11 |
| 555 Ribera de San Cosme - Insurg | 33 / 35 | 0.00 | 0.74 | 27-35 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.72 | 10-15 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.69 | 9-15 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 119 (27/29) a 107-108 (0/58)
2. Llevar **11 bicis** de 114 (21/21) a 112 (2/23)
3. Llevar **9 bicis** de 260 (17/18) a 008 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2323 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
