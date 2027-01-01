# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 15:25 (hora de Ciudad de México).

## Último pronóstico: 01/01 15:24 a 16:24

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
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.98 | 13-17 |
| 026 Reforma - Versalles | 1 / 11 | 0.84 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 1 / 25 | 0.75 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 11 | 0.68 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.67 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.52 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.47 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.47 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (17/17) a 041 (0/24)
2. Llevar **5 bicis** de 113 (10/13) a 112 (0/21)
3. Llevar **7 bicis** de 450 (19/27) a 026 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3248 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
