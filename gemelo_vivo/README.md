# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 08:30 (hora de Ciudad de México).

## Último pronóstico: 11/12 08:30 a 09:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 9 | 0.99 | 0.04 | 1-7 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.98 | 14-15 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.93 | 9-14 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.90 | 0.03 | 1-10 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.89 | 15-20 |
| 086 Sullivan-Insurgentes | 2 / 13 | 0.88 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 17 / 31 | 0.00 | 0.54 | 22-31 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.52 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 13 / 19 | 0.00 | 0.48 | 12-19 |
| 256 Gómez Farías-Sadi Carnot | 6 / 21 | 0.45 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (12/15) a 086 (2/13)
2. Llevar **12 bicis** de 116 (19/20) a 041 (4/31)
3. Llevar **7 bicis** de 026 (13/14) a 012 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1735 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
