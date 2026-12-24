# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 14:26 (hora de Ciudad de México).

## Último pronóstico: 24/12 14:26 a 15:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 31-34 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 0.99 | 26-29 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.98 | 24-30 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 26 | 0.81 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 24 | 0.74 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 17 | 0.63 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.59 | 6-11 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.48 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (34/34) a 114 (0/23)
2. Llevar **13 bicis** de 450 (29/29) a 115 (2/24)
3. Llevar **16 bicis** de 270 (30/30) a 041 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2674 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
