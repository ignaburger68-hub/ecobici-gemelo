# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 18:01 (hora de Ciudad de México).

## Último pronóstico: 10/12 18:01 a 19:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 11 / 11 | 0.18 | 0.97 | 1-10 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.96 | 32-34 |
| 008 Reforma - General Prim | 15 / 15 | 0.01 | 0.93 | 7-15 |
| 555 Ribera de San Cosme - Insurg | 21 / 31 | 0.00 | 0.91 | 29-31 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.91 | 5-9 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.88 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 3 / 21 | 0.85 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 14 / 20 | 0.00 | 0.79 | 15-20 |
| 010 Reforma - Ramírez | 3 / 23 | 0.51 | 0.00 | 3-14 |
| 003 Reforma - Insurgentes | 23 / 27 | 0.00 | 0.51 | 17-27 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (21/31) a 115 (3/21)
2. Llevar **11 bicis** de 029 (33/34) a 012 (1/14)
3. Llevar **9 bicis** de 260 (14/20) a 114 (11/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1704 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.085 |
| Persistencia 0/1 | 0.206 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
