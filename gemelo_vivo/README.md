# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 13:23 (hora de Ciudad de México).

## Último pronóstico: 15/12 13:23 a 14:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 1.00 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 1.00 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.92 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 2 / 32 | 0.85 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 10 / 11 | 0.02 | 0.85 | 4-11 |
| 026 Reforma - Versalles | 1 / 13 | 0.80 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.76 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 098 (27/29) a 041 (0/27)
2. Llevar **11 bicis** de 116 (19/21) a 010 (0/24)
3. Llevar **7 bicis** de 113 (10/11) a 260 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2028 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.198 | 0.091 |
| Persistencia 0/1 | 0.198 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
