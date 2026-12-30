# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 12:18 (hora de Ciudad de México).

## Último pronóstico: 30/12 12:18 a 13:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 119 Turín-Abraham González | 1 / 28 | 0.77 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.75 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.72 | 11-15 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.72 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.62 | 12-18 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.47 | 10-15 |
| 048 Independencia - Azueta | 2 / 11 | 0.39 | 0.01 | 0-7 |
| 114 Lucerna-Abraham González | 19 / 23 | 0.00 | 0.25 | 17-23 |
| 085 Rosas Moreno - Sullivan | 10 / 13 | 0.00 | 0.19 | 6-13 |
| 116 Londres-Roma | 18 / 23 | 0.00 | 0.17 | 15-22 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/15) a 119 (1/28)
2. Llevar **7 bicis** de 118 (17/18) a 086 (1/17)
3. Llevar **7 bicis** de 012 (13/15) a 256 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3092 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
