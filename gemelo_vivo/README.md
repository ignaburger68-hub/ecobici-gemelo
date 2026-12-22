# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 14:20 (hora de Ciudad de México).

## Último pronóstico: 22/12 14:20 a 15:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**25.3 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.69 | 7-14 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.66 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.64 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 9 | 0.06 | 0.60 | 2-9 |
| 008 Reforma - General Prim | 3 / 15 | 0.59 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 3 / 21 | 0.52 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.47 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 11 / 13 | 0.00 | 0.46 | 5-13 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.43 | 0.02 | 0-9 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (13/14) a 041 (0/32)
2. Llevar **5 bicis** de 026 (11/13) a 008 (3/15)
3. Llevar **13 bicis** de 031 (29/36) a 003 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2531 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
