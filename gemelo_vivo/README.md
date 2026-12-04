# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 13:24 (hora de Ciudad de México).

## Último pronóstico: 04/12 13:24 a 14:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.98 | 0.00 | 1-9 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.97 | 12-17 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.97 | 0.00 | 1-8 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.97 | 0.00 | 0-4 |
| 116 Londres-Roma | 17 / 18 | 0.00 | 0.86 | 13-18 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.80 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 30 / 31 | 0.00 | 0.77 | 23-31 |
| 048 Independencia - Azueta | 6 / 8 | 0.06 | 0.70 | 3-8 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.61 | 9-15 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 116 (17/18) a 086 (0/15)
2. Llevar **13 bicis** de 031 (30/31) a 041 (1/29)
3. Llevar **9 bicis** de 114 (17/17) a 256 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1253 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.222 | 0.077 |
| Persistencia 0/1 | 0.222 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
