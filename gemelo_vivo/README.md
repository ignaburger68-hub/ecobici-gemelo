# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 11:20 (hora de Ciudad de México).

## Último pronóstico: 25/12 11:20 a 12:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.98 | 29-34 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.67 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.65 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.41 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.40 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.14 | 0.00 | 1-6 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.13 | 9-14 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.13 | 9-14 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.08 | 0.00 | 1-5 |
| 010 Reforma - Ramírez | 5 / 26 | 0.06 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 555 (34/34) a 085 (1/13)
2. Llevar **5 bicis** de 012 (12/15) a 259 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2732 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
