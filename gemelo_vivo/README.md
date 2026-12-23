# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 07:27 (hora de Ciudad de México).

## Último pronóstico: 23/12 07:27 a 08:27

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
| 115 Roma-Dinamarca | 0 / 24 | 0.96 | 0.00 | 1-8 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.94 | 0.00 | 2-11 |
| 555 Ribera de San Cosme - Insurg | 12 / 31 | 0.68 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.65 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 5 / 16 | 0.56 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 3 / 22 | 0.52 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 33 / 34 | 0.00 | 0.50 | 25-33 |
| 270 De la República-Ponciano Arr | 7 / 30 | 0.43 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 9 / 21 | 0.36 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 7 / 31 | 0.27 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 255 (33/34) a 555 (12/31)
2. Llevar **7 bicis** de 119 (23/28) a 086 (5/16)
3. Llevar **6 bicis** de 003 (20/29) a 012 (3/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2574 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.108 |
| Persistencia | 0.182 | 0.096 |
| Persistencia 0/1 | 0.182 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
