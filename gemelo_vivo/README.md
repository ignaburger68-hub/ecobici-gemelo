# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 12:57 (hora de Ciudad de México).

## Último pronóstico: 09/12 12:57 a 13:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 2 km/h · día hábil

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
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.88 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.62 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 10 | 0.53 | 0.07 | 0-7 |
| 026 Reforma - Versalles | 8 / 11 | 0.01 | 0.48 | 5-11 |
| 012 Río Lerma - Villalongín | 7 / 11 | 0.02 | 0.47 | 4-11 |
| 114 Lucerna-Abraham González | 19 / 23 | 0.00 | 0.45 | 17-23 |
| 085 Rosas Moreno - Sullivan | 3 / 12 | 0.38 | 0.01 | 0-6 |
| 119 Turín-Abraham González | 3 / 18 | 0.33 | 0.02 | 3-13 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 256 (1/20)
2. Llevar **9 bicis** de 114 (19/23) a 263 (0/27)
3. Llevar **7 bicis** de 116 (14/18) a 041 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1611 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
