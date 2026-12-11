# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 07:33 (hora de Ciudad de México).

## Último pronóstico: 11/12 07:33 a 08:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.01 | 0.96 | 6-12 |
| 116 Londres-Roma | 15 / 19 | 0.00 | 0.86 | 16-19 |
| 270 De la República-Ponciano Arr | 26 / 27 | 0.00 | 0.83 | 18-26 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.72 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 22 | 0.62 | 0.01 | 2-13 |
| 555 Ribera de San Cosme - Insurg | 6 / 30 | 0.59 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 8 / 17 | 0.00 | 0.49 | 9-17 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.45 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.05 | 0.45 | 3-12 |
| 118 Liverpool-Dinamarca | 8 / 19 | 0.00 | 0.44 | 12-19 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (15/19) a 555 (6/30)
2. Llevar **13 bicis** de 270 (26/27) a 041 (3/27)
3. Llevar **6 bicis** de 012 (12/12) a 010 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1731 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
