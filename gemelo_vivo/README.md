# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 13:59 (hora de Ciudad de México).

## Último pronóstico: 30/12 13:59 a 14:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 1-8 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.97 | 8-15 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 7-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.94 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.86 | 13-19 |
| 010 Reforma - Ramírez | 2 / 27 | 0.85 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.67 | 5-11 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.58 | 16-23 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.53 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 11 / 13 | 0.01 | 0.39 | 6-13 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (18/19) a 041 (1/27)
2. Llevar **9 bicis** de 012 (15/15) a 010 (2/27)
3. Llevar **7 bicis** de 113 (15/15) a 086 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3099 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
