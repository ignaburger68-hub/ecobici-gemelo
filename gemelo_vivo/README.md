# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 06:59 (hora de Ciudad de México).

## Último pronóstico: 23/12 06:59 a 07:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.95 | 0.00 | 1-8 |
| 116 Londres-Roma | 1 / 21 | 0.60 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 14 / 31 | 0.51 | 0.00 | 0-9 |
| 255 José Rosas Moreno-Guillermo  | 33 / 34 | 0.00 | 0.45 | 25-33 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.31 | 0.01 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 6 / 31 | 0.29 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 9 / 17 | 0.29 | 0.00 | 0-9 |
| 112 Av. Morelos-Abraham González | 3 / 22 | 0.27 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 10 / 13 | 0.04 | 0.21 | 3-12 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 255 (33/34) a 555 (14/31)
2. Llevar **7 bicis** de 119 (24/29) a 008 (0/17)
3. Llevar **3 bicis** de 085 (10/13) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2572 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.187 | 0.108 |
| Persistencia | 0.183 | 0.096 |
| Persistencia 0/1 | 0.183 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
