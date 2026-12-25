# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 08:58 (hora de Ciudad de México).

## Último pronóstico: 25/12 08:58 a 09:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.98 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.94 | 29-34 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.65 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.32 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.27 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.21 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 3 / 14 | 0.11 | 0.00 | 1-6 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.10 | 9-14 |
| 114 Lucerna-Abraham González | 4 / 23 | 0.03 | 0.00 | 3-11 |
| 107-108 Tolsa-Balderas | 9 / 56 | 0.03 | 0.00 | 3-10 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 555 (34/34) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2722 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.174 | 0.094 |
| Persistencia 0/1 | 0.174 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
