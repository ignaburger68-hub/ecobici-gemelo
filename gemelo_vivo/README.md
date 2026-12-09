# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 14:50 (hora de Ciudad de México).

## Último pronóstico: 09/12 14:50 a 15:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 10 / 10 | 0.01 | 1.00 | 5-10 |
| 116 Londres-Roma | 18 / 18 | 0.00 | 1.00 | 13-18 |
| 119 Turín-Abraham González | 15 / 15 | 0.01 | 0.97 | 6-14 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.96 | 17-23 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.81 | 0.01 | 0-5 |
| 118 Liverpool-Dinamarca | 15 / 16 | 0.00 | 0.66 | 8-16 |
| 029 Reforma - Bucareli | 30 / 34 | 0.00 | 0.65 | 27-34 |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.65 | 11-19 |
| 113 General Prim-Versalles | 8 / 11 | 0.11 | 0.47 | 1-10 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (18/18) a 263 (0/27)
2. Llevar **8 bicis** de 086 (10/10) a 012 (1/12)
3. Llevar **13 bicis** de 029 (30/34) a 098 (3/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1619 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.082 |
| Persistencia 0/1 | 0.210 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
