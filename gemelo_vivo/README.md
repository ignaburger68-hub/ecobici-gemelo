# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 14:37 (hora de Ciudad de México).

## Último pronóstico: 28/12 14:37 a 15:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 15 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.96 | 10-17 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.86 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 7 / 8 | 0.03 | 0.78 | 3-8 |
| 010 Reforma - Ramírez | 2 / 25 | 0.75 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.71 | 14-20 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.67 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 25 | 0.66 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.56 | 20-27 |
| 003 Reforma - Insurgentes | 2 / 27 | 0.56 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (18/20) a 008 (0/15)
2. Llevar **8 bicis** de 118 (18/18) a 010 (2/25)
3. Llevar **4 bicis** de 048 (7/8) a 012 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2959 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
