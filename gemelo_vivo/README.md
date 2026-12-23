# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 10:35 (hora de Ciudad de México).

## Último pronóstico: 23/12 10:35 a 11:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.99 | 10-15 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 10-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.86 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.81 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.80 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.72 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.69 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.68 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 118 (19/19) a 270 (0/31)
2. Llevar **8 bicis** de 113 (15/15) a 041 (1/32)
3. Llevar **8 bicis** de 026 (15/15) a 112 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2587 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.182 | 0.095 |
| Persistencia 0/1 | 0.182 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
