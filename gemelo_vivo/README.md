# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 01:23 (hora de Ciudad de México).

## Último pronóstico: 24/12 22:47 a 23:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 32 / 34 | 0.00 | 0.56 | 30-34 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.36 | 11-15 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.08 | 15-19 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.07 | 0.00 | 1-4 |
| 048 Independencia - Azueta | 3 / 10 | 0.05 | 0.00 | 1-4 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.04 | 0.00 | 2-7 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.01 | 0.00 | 2-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.01 | 11-13 |
| 114 Lucerna-Abraham González | 4 / 23 | 0.01 | 0.00 | 2-5 |
| 026 Reforma - Versalles | 4 / 14 | 0.01 | 0.00 | 2-5 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 555 (32/34) a 020 (3/21)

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
