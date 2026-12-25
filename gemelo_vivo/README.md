# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 06:07 (hora de Ciudad de México).

## Último pronóstico: 25/12 06:06 a 07:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.7 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 1.00 | 0.00 | 0-1 |
| 555 Ribera de San Cosme - Insurg | 32 / 34 | 0.00 | 0.32 | 26-33 |
| 048 Independencia - Azueta | 2 / 10 | 0.18 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.15 | 0.00 | 1-4 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.06 | 11-14 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.06 | 0.00 | 1-5 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.00 | 0.03 | 7-12 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.01 | 0.00 | 2-5 |
| 114 Lucerna-Abraham González | 5 / 23 | 0.00 | 0.00 | 3-5 |
| 270 De la República-Ponciano Arr | 25 / 31 | 0.00 | 0.00 | 23-27 |

### Plan recomendado del camión

Ningún traslado mejora la hora lo suficiente.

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
