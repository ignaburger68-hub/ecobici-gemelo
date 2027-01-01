# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 14:28 (hora de Ciudad de México).

## Último pronóstico: 01/01 14:28 a 15:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 11 | 0.84 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 20 | 0.81 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 11 | 0.75 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 24 | 0.73 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.57 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.57 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.45 | 0.01 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.37 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 107-108 (33/55) a 010 (0/25)
2. Llevar **6 bicis** de 086 (12/17) a 115 (1/20)
3. Llevar **6 bicis** de 555 (17/33) a 026 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3244 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
