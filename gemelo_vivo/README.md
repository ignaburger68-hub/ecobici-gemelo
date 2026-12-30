# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 13:17 (hora de Ciudad de México).

## Último pronóstico: 30/12 13:16 a 14:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.96 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.85 | 9-15 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.67 | 9-15 |
| 119 Turín-Abraham González | 1 / 29 | 0.63 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.62 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.59 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 4 / 27 | 0.39 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.36 | 12-19 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.25 | 15-22 |
| 031 Hamburgo - Insurgentes | 30 / 37 | 0.00 | 0.24 | 27-37 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/15) a 041 (2/29)
2. Llevar **6 bicis** de 012 (13/15) a 256 (0/23)
3. Llevar **6 bicis** de 118 (15/19) a 086 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3096 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.165 | 0.089 |
| Persistencia 0/1 | 0.165 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
