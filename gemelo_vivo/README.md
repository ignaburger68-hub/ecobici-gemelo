# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 11:43 (hora de Ciudad de México).

## Último pronóstico: 07/12 11:43 a 12:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.99 | 18-22 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.83 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 11 / 12 | 0.00 | 0.80 | 7-12 |
| 031 Hamburgo - Insurgentes | 31 / 32 | 0.00 | 0.77 | 24-32 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.73 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.72 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.70 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.69 | 12-17 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.56 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 114 (22/22) a 048 (0/10)
2. Llevar **7 bicis** de 113 (11/12) a 256 (1/19)
3. Llevar **15 bicis** de 031 (31/32) a 270 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1462 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.217 | 0.095 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
