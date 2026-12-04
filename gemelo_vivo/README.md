# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 08:10 (hora de Ciudad de México).

## Último pronóstico: 04/12 08:10 a 09:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 2 / 27 | 1.00 | 0.00 | 0-0 |
| 117 Londres-Nápoles | 23 / 26 | 0.00 | 0.99 | 24-26 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 8 / 12 | 0.00 | 0.93 | 10-12 |
| 555 Ribera de San Cosme - Insurg | 5 / 31 | 0.92 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.91 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.86 | 0.00 | 0-4 |
| 116 Londres-Roma | 14 / 18 | 0.00 | 0.76 | 11-18 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.70 | 0.01 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 14 / 25 | 0.62 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (23/26) a 263 (2/27)
2. Llevar **8 bicis** de 113 (8/12) a 256 (7/20)
3. Llevar **12 bicis** de 116 (14/18) a 555 (5/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1231 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.222 | 0.092 |
| Persistencia | 0.225 | 0.076 |
| Persistencia 0/1 | 0.225 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
