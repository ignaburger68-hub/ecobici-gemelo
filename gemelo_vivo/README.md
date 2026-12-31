# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 10:09 (hora de Ciudad de México).

## Último pronóstico: 31/12 10:09 a 11:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 11 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.97 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.74 | 10-14 |
| 085 Rosas Moreno - Sullivan | 9 / 10 | 0.00 | 0.63 | 6-10 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.50 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.38 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.34 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 4 / 22 | 0.19 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 22 / 26 | 0.00 | 0.16 | 19-25 |
| 270 De la República-Ponciano Arr | 5 / 30 | 0.12 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 012 (13/14) a 048 (0/11)
2. Llevar **4 bicis** de 085 (9/10) a 086 (0/17)
3. Llevar **11 bicis** de 003 (22/26) a 041 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3154 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.090 |
| Persistencia 0/1 | 0.162 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
