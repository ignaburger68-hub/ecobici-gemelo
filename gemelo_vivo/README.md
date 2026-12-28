# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 14:23 (hora de Ciudad de México).

## Último pronóstico: 28/12 14:23 a 15:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.98 | 5-9 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.98 | 7-13 |
| 008 Reforma - General Prim | 1 / 15 | 0.83 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.76 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.73 | 11-18 |
| 003 Reforma - Insurgentes | 2 / 27 | 0.71 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 1 / 28 | 0.70 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (20/20) a 010 (0/25)
2. Llevar **6 bicis** de 048 (9/9) a 008 (1/15)
3. Llevar **7 bicis** de 113 (14/14) a 256 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2958 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
