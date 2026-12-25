# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 07:18 (hora de Ciudad de México).

## Último pronóstico: 25/12 07:18 a 08:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.98 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.53 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 33 / 34 | 0.00 | 0.41 | 25-33 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.25 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 2 / 10 | 0.23 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.18 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.13 | 8-14 |
| 026 Reforma - Versalles | 3 / 14 | 0.10 | 0.00 | 1-6 |
| 107-108 Tolsa-Balderas | 8 / 56 | 0.10 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.00 | 0.05 | 6-13 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 555 (33/34) a 085 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2715 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.181 | 0.108 |
| Persistencia | 0.174 | 0.094 |
| Persistencia 0/1 | 0.174 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
