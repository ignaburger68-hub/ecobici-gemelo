# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 10:37 (hora de Ciudad de México).

## Último pronóstico: 25/12 10:37 a 11:37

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
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 31-34 |
| 048 Independencia - Azueta | 2 / 10 | 0.39 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.34 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.24 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.15 | 10-15 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.14 | 10-15 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.09 | 0.00 | 1-5 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.07 | 0.00 | 1-6 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 26 | 0.05 | 0.00 | 1-5 |
| 026 Reforma - Versalles | 4 / 14 | 0.04 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 555 (34/34) a 041 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2729 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
