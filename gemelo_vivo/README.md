# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 08:16 (hora de Ciudad de México).

## Último pronóstico: 11/12 08:16 a 09:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 026 Reforma - Versalles | 10 / 12 | 0.00 | 0.83 | 6-12 |
| 113 General Prim-Versalles | 8 / 14 | 0.00 | 0.83 | 11-14 |
| 256 Gómez Farías-Sadi Carnot | 7 / 21 | 0.65 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 6 / 13 | 0.64 | 0.02 | 0-6 |
| 270 De la República-Ponciano Arr | 28 / 29 | 0.00 | 0.58 | 16-27 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.52 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 13 / 19 | 0.00 | 0.52 | 13-19 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.49 | 0.03 | 3-17 |
| 012 Río Lerma - Villalongín | 4 / 15 | 0.43 | 0.02 | 1-10 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (20/20) a 256 (7/21)
2. Llevar **7 bicis** de 113 (8/14) a 041 (4/30)
3. Llevar **5 bicis** de 026 (10/12) a 086 (6/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1734 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
