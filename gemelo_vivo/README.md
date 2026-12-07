# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 13:26 (hora de Ciudad de México).

## Último pronóstico: 07/12 13:26 a 14:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 13 | 0.01 | 0.98 | 8-13 |
| 555 Ribera de San Cosme - Insurg | 1 / 32 | 0.87 | 0.00 | 0-8 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.82 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.74 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 10 | 0.71 | 0.02 | 0-6 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.67 | 15-22 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.66 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.64 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.60 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (13/13) a 555 (1/32)
2. Llevar **11 bicis** de 114 (21/22) a 041 (2/30)
3. Llevar **9 bicis** de 117 (26/29) a 256 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1469 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.095 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
