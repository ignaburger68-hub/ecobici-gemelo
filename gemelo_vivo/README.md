# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 15:48 (hora de Ciudad de México).

## Último pronóstico: 07/12 15:48 a 16:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.98 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.97 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.97 | 0.00 | 1-9 |
| 119 Turín-Abraham González | 23 / 24 | 0.00 | 0.85 | 19-24 |
| 555 Ribera de San Cosme - Insurg | 2 / 29 | 0.76 | 0.00 | 1-11 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.72 | 15-21 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.72 | 14-22 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.69 | 12-17 |
| 118 Liverpool-Dinamarca | 5 / 18 | 0.44 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.36 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 119 (23/24) a 041 (0/30)
2. Llevar **10 bicis** de 114 (19/21) a 555 (2/29)
3. Llevar **6 bicis** de 008 (16/17) a 085 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1479 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
