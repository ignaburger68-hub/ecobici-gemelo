# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 12:32 (hora de Ciudad de México).

## Último pronóstico: 30/12 12:32 a 13:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.83 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 1 / 28 | 0.70 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.69 | 13-18 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.66 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.55 | 11-15 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.54 | 10-15 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.45 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.40 | 17-23 |
| 117 Londres-Nápoles | 25 / 29 | 0.00 | 0.17 | 21-28 |
| 085 Rosas Moreno - Sullivan | 9 / 14 | 0.00 | 0.13 | 6-13 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 118 (17/18) a 041 (1/27)
2. Llevar **8 bicis** de 113 (13/15) a 119 (1/28)
3. Llevar **7 bicis** de 012 (13/15) a 086 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3093 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
