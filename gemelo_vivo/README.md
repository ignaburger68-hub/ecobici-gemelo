# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 16:07 (hora de Ciudad de México).

## Último pronóstico: 01/01 16:07 a 17:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 24 | 0.82 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 3 / 33 | 0.75 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 1 / 11 | 0.70 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 12 / 14 | 0.00 | 0.59 | 8-14 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.57 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 3 / 30 | 0.47 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 2 / 10 | 0.47 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.46 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 2 / 11 | 0.36 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (12/14) a 555 (3/33)
2. Llevar **5 bicis** de 113 (10/13) a 256 (0/22)
3. Llevar **13 bicis** de 107-108 (33/55) a 041 (1/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3251 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.160 | 0.087 |
| Persistencia 0/1 | 0.160 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
