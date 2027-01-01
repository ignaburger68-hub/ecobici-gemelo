# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 16:21 (hora de Ciudad de México).

## Último pronóstico: 01/01 16:21 a 17:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.89 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 1 / 10 | 0.72 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 12 / 14 | 0.00 | 0.60 | 9-14 |
| 026 Reforma - Versalles | 1 / 11 | 0.52 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 2 / 19 | 0.51 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 24 | 0.47 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 3 / 30 | 0.43 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 11 | 0.32 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (12/14) a 555 (2/33)
2. Llevar **6 bicis** de 113 (11/13) a 256 (0/22)
3. Llevar **4 bicis** de 086 (10/17) a 263 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3252 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
