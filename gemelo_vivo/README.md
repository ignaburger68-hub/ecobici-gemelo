# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 13:54 (hora de Ciudad de México).

## Último pronóstico: 09/12 13:53 a 14:53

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
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.89 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 9 | 0.81 | 0.04 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.80 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.80 | 18-23 |
| 026 Reforma - Versalles | 9 / 11 | 0.00 | 0.76 | 7-11 |
| 116 Londres-Roma | 15 / 18 | 0.00 | 0.68 | 11-18 |
| 119 Turín-Abraham González | 8 / 15 | 0.00 | 0.60 | 9-15 |
| 012 Río Lerma - Villalongín | 2 / 12 | 0.46 | 0.11 | 1-11 |
| 086 Sullivan-Insurgentes | 5 / 10 | 0.09 | 0.45 | 3-10 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 041 (1/29)
2. Llevar **9 bicis** de 116 (15/18) a 263 (1/27)
3. Llevar **5 bicis** de 026 (9/11) a 048 (1/9)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1615 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
