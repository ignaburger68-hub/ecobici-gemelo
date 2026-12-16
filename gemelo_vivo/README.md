# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 19:34 (hora de Ciudad de México).

## Último pronóstico: 15/12 19:34 a 20:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 26 / 26 | 0.00 | 1.00 | 18-26 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 0.99 | 23-29 |
| 041 Reforma - Av. de la Repúblic | 27 / 27 | 0.00 | 0.99 | 22-27 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.99 | 25-31 |
| 112 Av. Morelos-Abraham González | 21 / 21 | 0.00 | 0.99 | 16-21 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.99 | 26-31 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 0.99 | 4-8 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.01 | 0.98 | 8-13 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/29) a 031 (2/33)
2. Llevar **14 bicis** de 041 (27/27) a 008 (0/16)
3. Llevar **13 bicis** de 260 (19/19) a 115 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2054 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.092 |
| Persistencia 0/1 | 0.199 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
