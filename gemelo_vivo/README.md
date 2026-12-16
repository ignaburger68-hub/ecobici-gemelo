# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 18:09 (hora de Ciudad de México).

## Último pronóstico: 15/12 18:09 a 19:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 2 / 33 | 0.98 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 22 | 0.98 | 0.01 | 3-15 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.98 | 14-19 |
| 020 Reforma- Río Támesis | 1 / 17 | 0.97 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 1 / 21 | 0.96 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 7 / 8 | 0.04 | 0.94 | 5-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/29) a 031 (2/33)
2. Llevar **17 bicis** de 450 (29/29) a 115 (1/21)
3. Llevar **13 bicis** de 260 (18/19) a 020 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2048 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
