# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 07:48 (hora de Ciudad de México).

## Último pronóstico: 11/12 07:48 a 08:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 0.92 | 16-28 |
| 555 Ribera de San Cosme - Insurg | 5 / 29 | 0.84 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 4 / 12 | 0.73 | 0.06 | 0-7 |
| 116 Londres-Roma | 15 / 21 | 0.00 | 0.72 | 15-21 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.66 | 0.00 | 2-11 |
| 020 Reforma- Río Támesis | 12 / 19 | 0.00 | 0.47 | 9-18 |
| 026 Reforma - Versalles | 6 / 12 | 0.01 | 0.38 | 6-12 |
| 012 Río Lerma - Villalongín | 5 / 14 | 0.37 | 0.02 | 0-8 |
| 048 Independencia - Azueta | 5 / 10 | 0.35 | 0.02 | 0-6 |
| 118 Liverpool-Dinamarca | 9 / 19 | 0.00 | 0.34 | 10-19 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (15/21) a 555 (5/29)
2. Llevar **5 bicis** de 020 (12/19) a 086 (4/12)
3. Llevar **10 bicis** de 270 (29/29) a 041 (8/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1732 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
