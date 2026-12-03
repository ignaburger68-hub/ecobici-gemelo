# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 09:03 (hora de Ciudad de México).

## Último pronóstico: 03/12 09:03 a 10:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 11-14 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 1.00 | 28-29 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 1.00 | 9-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 21 / 24 | 0.00 | 0.97 | 20-24 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.96 | 15-19 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.96 | 0.17 | 0-4 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 0.95 | 31-34 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.93 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (28/29) a 555 (6/30)
2. Llevar **16 bicis** de 008 (17/17) a 256 (0/21)
3. Llevar **13 bicis** de 113 (14/14) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1163 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.039 |
| Sin resincronizar | 0.233 | 0.087 |
| Persistencia | 0.237 | 0.067 |
| Persistencia 0/1 | 0.237 | 0.067 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
