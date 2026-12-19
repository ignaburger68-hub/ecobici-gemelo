# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 16:21 (hora de Ciudad de México).

## Último pronóstico: 19/12 16:21 a 17:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 6-11 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.97 | 10-15 |
| 119 Turín-Abraham González | 28 / 29 | 0.00 | 0.92 | 24-29 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.89 | 17-22 |
| 031 Hamburgo - Insurgentes | 34 / 35 | 0.00 | 0.88 | 28-35 |
| 114 Lucerna-Abraham González | 19 / 20 | 0.00 | 0.85 | 16-20 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.71 | 0.02 | 1-10 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.65 | 13-18 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.63 | 21-28 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 119 (28/29) a 041 (0/29)
2. Llevar **17 bicis** de 031 (34/35) a 107-108 (2/58)
3. Llevar **7 bicis** de 116 (21/22) a 086 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2327 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
