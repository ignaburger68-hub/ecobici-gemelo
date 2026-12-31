# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 20:53 (hora de Ciudad de México).

## Último pronóstico: 30/12 20:53 a 21:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.0 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 11-16 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.98 | 16-23 |
| 003 Reforma - Insurgentes | 28 / 28 | 0.00 | 0.96 | 21-28 |
| 263 Sadi Carnot - Gómez Farias | 28 / 29 | 0.00 | 0.84 | 26-29 |
| 020 Reforma- Río Támesis | 21 / 22 | 0.00 | 0.73 | 17-22 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.61 | 14-19 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.41 | 11-16 |
| 256 Gómez Farías-Sadi Carnot | 21 / 23 | 0.00 | 0.36 | 15-23 |
| 010 Reforma - Ramírez | 4 / 27 | 0.34 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 29 / 34 | 0.00 | 0.34 | 27-34 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (16/16) a 010 (4/27)
2. Llevar **6 bicis** de 115 (23/23) a 026 (4/15)
3. Llevar **10 bicis** de 003 (28/28) a 041 (6/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3128 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.090 |
| Persistencia 0/1 | 0.164 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
