# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 14:06 (hora de Ciudad de México).

## Último pronóstico: 15/12 14:06 a 15:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 32 | 0.98 | 0.00 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 0.98 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.97 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 9 | 0.31 | 0.96 | 0-8 |
| 113 General Prim-Versalles | 12 / 12 | 0.03 | 0.94 | 4-12 |
| 003 Reforma - Insurgentes | 1 / 31 | 0.88 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.83 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (16/21) a 010 (0/22)
2. Llevar **7 bicis** de 113 (12/12) a 041 (0/26)
3. Llevar **12 bicis** de 098 (27/29) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2031 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
