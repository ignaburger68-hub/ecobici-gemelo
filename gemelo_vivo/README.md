# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 07:41 (hora de Ciudad de México).

## Último pronóstico: 23/12 07:41 a 08:41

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
| 026 Reforma - Versalles | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.94 | 0.00 | 1-10 |
| 010 Reforma - Ramírez | 1 / 24 | 0.94 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 7 / 32 | 0.89 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 5 / 16 | 0.65 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 5 / 13 | 0.63 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 9 / 31 | 0.58 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 24 | 0.55 | 0.00 | 1-9 |
| 450 Ramos Arizpe- Av México Teno | 13 / 30 | 0.55 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.50 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 255 (33/34) a 555 (7/32)
2. Llevar **12 bicis** de 119 (22/29) a 010 (1/24)
3. Llevar **9 bicis** de 029 (16/32) a 270 (9/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2575 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
