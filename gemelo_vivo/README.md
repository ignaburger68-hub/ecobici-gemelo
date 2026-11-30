# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 07:51 (hora de Ciudad de México).

## Último pronóstico: 30/11 07:51 a 08:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 010 Reforma - Ramírez | 0 / 23 | 1.00 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 0 / 14 | 1.00 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.87 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 4 / 29 | 0.86 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 16 | 0.81 | 0.01 | 2-10 |
| 048 Independencia - Azueta | 2 / 10 | 0.79 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 5 / 12 | 0.76 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 5 / 32 | 0.70 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 115 (12/21) a 010 (0/23)
2. Llevar **13 bicis** de 119 (22/28) a 263 (0/29)
3. Llevar **9 bicis** de 118 (13/19) a 086 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

945 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.059 |
| Persistencia 0/1 | 0.237 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
