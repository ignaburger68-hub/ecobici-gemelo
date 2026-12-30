# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 14:13 (hora de Ciudad de México).

## Último pronóstico: 30/12 14:13 a 15:13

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
| 010 Reforma - Ramírez | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.93 | 8-15 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.82 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 13 / 14 | 0.00 | 0.79 | 9-14 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.77 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 32 / 36 | 0.00 | 0.68 | 31-36 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.66 | 6-13 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.60 | 5-11 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.56 | 16-23 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 031 (32/36) a 010 (0/27)
2. Llevar **9 bicis** de 012 (15/15) a 041 (2/27)
3. Llevar **7 bicis** de 085 (13/14) a 256 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3100 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
