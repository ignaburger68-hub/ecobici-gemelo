# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 06:30 (hora de Ciudad de México).

## Último pronóstico: 23/12 06:30 a 07:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 21 | 1.00 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.97 | 0.00 | 1-7 |
| 008 Reforma - General Prim | 1 / 17 | 0.59 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 33 / 34 | 0.00 | 0.51 | 28-34 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.23 | 12-20 |
| 086 Sullivan-Insurgentes | 14 / 17 | 0.01 | 0.18 | 6-16 |
| 115 Roma-Dinamarca | 2 / 24 | 0.16 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 9 / 13 | 0.01 | 0.14 | 5-12 |
| 012 Río Lerma - Villalongín | 4 / 12 | 0.09 | 0.02 | 2-8 |
| 041 Reforma - Av. de la Repúblic | 6 / 32 | 0.09 | 0.00 | 2-10 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 255 (33/34) a 116 (0/21)
2. Llevar **5 bicis** de 260 (19/21) a 118 (0/19)
3. Llevar **3 bicis** de 086 (14/17) a 008 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2571 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
