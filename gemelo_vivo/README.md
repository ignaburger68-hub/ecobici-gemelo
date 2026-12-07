# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 07:27 (hora de Ciudad de México).

## Último pronóstico: 07/12 07:27 a 08:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.98 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 13 / 17 | 0.00 | 0.84 | 14-17 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.82 | 0.00 | 0-4 |
| 116 Londres-Roma | 1 / 23 | 0.71 | 0.00 | 2-12 |
| 255 José Rosas Moreno-Guillermo  | 9 / 29 | 0.68 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.64 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.01 | 0.56 | 6-14 |
| 263 Sadi Carnot - Gómez Farias | 5 / 25 | 0.49 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (13/17) a 555 (0/29)
2. Llevar **8 bicis** de 012 (12/14) a 086 (1/16)
3. Llevar **7 bicis** de 113 (7/15) a 010 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1444 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
