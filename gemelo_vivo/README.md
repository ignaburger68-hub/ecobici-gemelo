# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 12:04 (hora de Ciudad de México).

## Último pronóstico: 30/12 12:04 a 13:04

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
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.97 | 12-18 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.79 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 27 | 0.78 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.73 | 10-15 |
| 048 Independencia - Azueta | 2 / 11 | 0.55 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 27 / 29 | 0.00 | 0.41 | 23-29 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.34 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.33 | 9-15 |
| 020 Reforma- Río Támesis | 3 / 18 | 0.24 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 19 / 23 | 0.00 | 0.18 | 17-23 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 118 (18/18) a 119 (1/27)
2. Llevar **8 bicis** de 113 (14/15) a 086 (1/17)
3. Llevar **4 bicis** de 117 (27/29) a 048 (2/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3091 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
