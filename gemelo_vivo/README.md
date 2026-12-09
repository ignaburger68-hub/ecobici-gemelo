# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 14:36 (hora de Ciudad de México).

## Último pronóstico: 09/12 14:36 a 15:36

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
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 1-12 |
| 116 Londres-Roma | 18 / 18 | 0.00 | 0.97 | 13-18 |
| 086 Sullivan-Insurgentes | 8 / 10 | 0.01 | 0.90 | 6-10 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.79 | 0.01 | 0-6 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.76 | 15-22 |
| 119 Turín-Abraham González | 13 / 16 | 0.01 | 0.75 | 8-16 |
| 026 Reforma - Versalles | 9 / 11 | 0.06 | 0.64 | 3-11 |
| 048 Independencia - Azueta | 3 / 9 | 0.56 | 0.11 | 0-8 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.53 | 10-19 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (18/18) a 263 (0/27)
2. Llevar **6 bicis** de 086 (8/10) a 041 (0/29)
3. Llevar **6 bicis** de 119 (13/16) a 012 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1618 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
