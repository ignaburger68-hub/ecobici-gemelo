# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 14:34 (hora de Ciudad de México).

## Último pronóstico: 02/12 14:34 a 15:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 18 | 0.98 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 0 / 9 | 0.95 | 0.09 | 0-7 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.91 | 0.12 | 1-13 |
| 256 Gómez Farías-Sadi Carnot | 2 / 18 | 0.91 | 0.00 | 0-7 |
| 107-108 Tolsa-Balderas | 11 / 12 | 0.04 | 0.89 | 4-12 |
| 119 Turín-Abraham González | 16 / 18 | 0.00 | 0.83 | 13-18 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.81 | 0.00 | 1-9 |
| 008 Reforma - General Prim | 1 / 13 | 0.78 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 3 / 22 | 0.76 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 119 (16/18) a 256 (2/18)
2. Llevar **7 bicis** de 107-108 (11/12) a 115 (3/22)
3. Llevar **6 bicis** de 113 (11/14) a 112 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1115 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.060 |
| Persistencia 0/1 | 0.241 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
