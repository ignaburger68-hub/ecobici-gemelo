# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 20:25 (hora de Ciudad de México).

## Último pronóstico: 30/12 20:25 a 21:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.97 | 12-16 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.94 | 17-23 |
| 255 José Rosas Moreno-Guillermo  | 34 / 35 | 0.00 | 0.90 | 31-35 |
| 020 Reforma- Río Támesis | 20 / 21 | 0.00 | 0.82 | 17-21 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.79 | 6-10 |
| 029 Reforma - Bucareli | 28 / 31 | 0.00 | 0.70 | 25-31 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.66 | 14-19 |
| 010 Reforma - Ramírez | 3 / 26 | 0.62 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 21 / 23 | 0.00 | 0.58 | 17-23 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (15/16) a 010 (3/26)
2. Llevar **12 bicis** de 255 (34/35) a 041 (3/27)
3. Llevar **11 bicis** de 029 (28/31) a 112 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3126 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
