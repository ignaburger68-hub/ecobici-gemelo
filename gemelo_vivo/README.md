# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 09:19 (hora de Ciudad de México).

## Último pronóstico: 03/12 09:19 a 10:19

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
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 13-14 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 1.00 | 8-12 |
| 117 Londres-Nápoles | 26 / 28 | 0.00 | 0.99 | 26-28 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.97 | 0.15 | 0-4 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.97 | 20-24 |
| 031 Hamburgo - Insurgentes | 27 / 30 | 0.00 | 0.95 | 26-30 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 117 (26/28) a 256 (0/21)
2. Llevar **12 bicis** de 113 (14/14) a 086 (0/17)
3. Llevar **17 bicis** de 118 (19/19) a 041 (0/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1164 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
