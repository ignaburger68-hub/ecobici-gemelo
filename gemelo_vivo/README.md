# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 06:49 (hora de Ciudad de México).

## Último pronóstico: 25/12 06:49 a 07:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.94 | 26-33 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.32 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.25 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.16 | 10-14 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.16 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.07 | 0.00 | 1-6 |
| 107-108 Tolsa-Balderas | 8 / 56 | 0.04 | 0.00 | 2-9 |
| 026 Reforma - Versalles | 3 / 14 | 0.04 | 0.00 | 1-6 |
| 270 De la República-Ponciano Arr | 26 / 31 | 0.00 | 0.04 | 23-29 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 555 (34/34) a 085 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2713 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.182 | 0.108 |
| Persistencia | 0.175 | 0.094 |
| Persistencia 0/1 | 0.175 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
