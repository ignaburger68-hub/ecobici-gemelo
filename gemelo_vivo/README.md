# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 19:36 (hora de Ciudad de México).

## Último pronóstico: 04/12 19:36 a 20:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.97 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 25 | 0.93 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 17 | 0.89 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 24 | 0.78 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.70 | 21-32 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.68 | 9-17 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.68 | 0.00 | 0-9 |
| 008 Reforma - General Prim | 3 / 14 | 0.58 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 27 / 31 | 0.00 | 0.58 | 22-31 |
| 115 Roma-Dinamarca | 3 / 27 | 0.55 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (27/31) a 003 (1/25)
2. Llevar **11 bicis** de 555 (22/29) a 020 (1/17)
3. Llevar **8 bicis** de 260 (14/20) a 012 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1279 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.095 |
| Persistencia | 0.221 | 0.080 |
| Persistencia 0/1 | 0.221 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
