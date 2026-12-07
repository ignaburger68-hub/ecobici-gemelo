# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 12:57 (hora de Ciudad de México).

## Último pronóstico: 07/12 12:57 a 13:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 1.00 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 0 / 32 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.99 | 6-12 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.99 | 17-22 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.92 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.85 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 10 | 0.79 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.78 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (22/22) a 555 (0/32)
2. Llevar **7 bicis** de 113 (12/12) a 256 (0/19)
3. Llevar **12 bicis** de 117 (27/29) a 270 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1467 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
