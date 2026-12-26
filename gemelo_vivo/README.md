# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 09:27 (hora de Ciudad de México).

## Último pronóstico: 26/12 09:27 a 10:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 23 / 23 | 0.00 | 1.00 | 20-23 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.91 | 0.00 | 2-15 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.44 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.41 | 0.00 | 1-7 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.34 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 17 / 23 | 0.00 | 0.13 | 15-22 |
| 012 Río Lerma - Villalongín | 9 / 14 | 0.00 | 0.12 | 7-13 |
| 085 Rosas Moreno - Sullivan | 10 / 14 | 0.00 | 0.11 | 7-13 |
| 118 Liverpool-Dinamarca | 12 / 18 | 0.00 | 0.10 | 11-17 |
| 031 Hamburgo - Insurgentes | 4 / 36 | 0.08 | 0.00 | 2-11 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (23/23) a 041 (0/31)
2. Llevar **9 bicis** de 115 (17/23) a 112 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2795 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
