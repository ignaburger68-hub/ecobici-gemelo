# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 12:26 (hora de Ciudad de México).

## Último pronóstico: 07/12 12:26 a 13:26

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
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.99 | 19-22 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.98 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.82 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 10 | 0.80 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.79 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 3 / 32 | 0.75 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.72 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 114 (22/22) a 270 (0/30)
2. Llevar **8 bicis** de 113 (13/13) a 041 (0/30)
3. Llevar **14 bicis** de 029 (26/33) a 555 (3/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1465 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
