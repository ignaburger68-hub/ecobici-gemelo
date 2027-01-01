# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 15:10 (hora de Ciudad de México).

## Último pronóstico: 01/01 15:10 a 16:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 11 | 0.91 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 1 / 25 | 0.78 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.73 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.69 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.63 | 12-17 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.56 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.51 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.49 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 2 / 10 | 0.48 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (15/17) a 026 (1/11)
2. Llevar **11 bicis** de 107-108 (33/55) a 041 (0/24)
3. Llevar **10 bicis** de 107-108 (33/55) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3247 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
