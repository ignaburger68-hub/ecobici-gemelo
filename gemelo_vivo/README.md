# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 13:45 (hora de Ciudad de México).

## Último pronóstico: 30/12 13:45 a 14:45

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
| 113 General Prim-Versalles | 15 / 15 | 0.01 | 0.97 | 7-15 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.96 | 5-11 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.86 | 0.00 | 1-8 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.79 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 27 | 0.75 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.69 | 12-19 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.67 | 8-15 |
| 031 Hamburgo - Insurgentes | 31 / 35 | 0.00 | 0.52 | 27-35 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.51 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 10 / 12 | 0.02 | 0.41 | 5-12 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 031 (31/35) a 041 (3/27)
2. Llevar **11 bicis** de 118 (17/19) a 010 (3/27)
3. Llevar **6 bicis** de 048 (11/11) a 086 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3098 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
