# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 09:13 (hora de Ciudad de México).

## Último pronóstico: 26/12 09:13 a 10:13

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
| 116 Londres-Roma | 22 / 22 | 0.00 | 1.00 | 20-22 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.88 | 0.00 | 2-13 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.37 | 0.00 | 1-8 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.36 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.28 | 0.00 | 1-7 |
| 031 Hamburgo - Insurgentes | 3 / 36 | 0.14 | 0.00 | 1-9 |
| 555 Ribera de San Cosme - Insurg | 24 / 34 | 0.00 | 0.13 | 24-34 |
| 118 Liverpool-Dinamarca | 12 / 18 | 0.00 | 0.11 | 11-17 |
| 085 Rosas Moreno - Sullivan | 10 / 14 | 0.00 | 0.11 | 7-13 |
| 048 Independencia - Azueta | 4 / 11 | 0.02 | 0.08 | 3-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (22/22) a 041 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2794 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
