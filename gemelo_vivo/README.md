# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 11:49 (hora de Ciudad de México).

## Último pronóstico: 30/12 11:49 a 12:49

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
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.98 | 13-18 |
| 048 Independencia - Azueta | 1 / 11 | 0.76 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.76 | 24-29 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.75 | 11-15 |
| 119 Turín-Abraham González | 1 / 27 | 0.72 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 33 / 35 | 0.00 | 0.70 | 30-35 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.67 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.00 | 0.46 | 9-14 |
| 041 Reforma - Av. de la Repúblic | 4 / 26 | 0.28 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.25 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 031 (33/35) a 119 (1/27)
2. Llevar **6 bicis** de 117 (28/29) a 048 (1/11)
3. Llevar **7 bicis** de 118 (18/18) a 086 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3090 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
