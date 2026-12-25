# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 11:48 (hora de Ciudad de México).

## Último pronóstico: 25/12 11:48 a 12:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.00 | 0.97 | 9-14 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.77 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.61 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.55 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.52 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.20 | 10-15 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.17 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 31 / 34 | 0.00 | 0.14 | 25-33 |
| 107-108 Tolsa-Balderas | 4 / 56 | 0.09 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 086 (14/14) a 259 (0/26)
2. Llevar **9 bicis** de 555 (31/34) a 041 (1/29)
3. Llevar **6 bicis** de 012 (13/15) a 085 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2734 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.173 | 0.093 |
| Persistencia 0/1 | 0.173 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
