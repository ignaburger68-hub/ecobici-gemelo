# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 07:56 (hora de Ciudad de México).

## Último pronóstico: 23/12 07:56 a 08:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 2 / 32 | 0.95 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 5 / 22 | 0.74 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 9 / 31 | 0.59 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 6 / 13 | 0.54 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 26 | 0.54 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 33 / 34 | 0.00 | 0.43 | 25-33 |
| 115 Roma-Dinamarca | 1 / 24 | 0.43 | 0.00 | 2-11 |
| 450 Ramos Arizpe- Av México Teno | 10 / 30 | 0.42 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 7 / 13 | 0.42 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 255 (33/34) a 555 (2/32)
2. Llevar **10 bicis** de 003 (18/28) a 086 (0/17)
3. Llevar **10 bicis** de 119 (19/29) a 256 (5/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2576 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
