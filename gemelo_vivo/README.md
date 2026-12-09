# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 13:39 (hora de Ciudad de México).

## Último pronóstico: 09/12 13:39 a 14:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 9 | 0.99 | 0.03 | 0-5 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 18-23 |
| 116 Londres-Roma | 17 / 18 | 0.00 | 0.90 | 14-18 |
| 026 Reforma - Versalles | 10 / 11 | 0.00 | 0.88 | 8-11 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.85 | 9-13 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.70 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 8 / 16 | 0.01 | 0.51 | 9-16 |
| 086 Sullivan-Insurgentes | 6 / 10 | 0.09 | 0.46 | 3-10 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.46 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.43 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 116 (17/18) a 048 (0/9)
2. Llevar **13 bicis** de 114 (23/23) a 041 (4/29)
3. Llevar **7 bicis** de 113 (12/13) a 263 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1614 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
