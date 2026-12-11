# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 07:19 (hora de Ciudad de México).

## Último pronóstico: 11/12 07:19 a 08:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.01 | 0.99 | 6-12 |
| 116 Londres-Roma | 15 / 19 | 0.00 | 0.79 | 16-19 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.74 | 0.00 | 1-6 |
| 086 Sullivan-Insurgentes | 8 / 10 | 0.11 | 0.64 | 3-10 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.01 | 0.64 | 5-13 |
| 270 De la República-Ponciano Arr | 25 / 27 | 0.00 | 0.64 | 19-26 |
| 555 Ribera de San Cosme - Insurg | 6 / 30 | 0.64 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 22 / 24 | 0.00 | 0.58 | 17-24 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.51 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 1 / 21 | 0.46 | 0.00 | 3-14 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (15/19) a 555 (6/30)
2. Llevar **6 bicis** de 012 (12/12) a 041 (4/27)
3. Llevar **10 bicis** de 010 (22/24) a 114 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1730 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.207 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
