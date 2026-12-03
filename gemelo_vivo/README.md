# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 08:20 (hora de Ciudad de México).

## Último pronóstico: 03/12 08:20 a 09:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 555 Ribera de San Cosme - Insurg | 0 / 26 | 1.00 | 0.00 | 0-1 |
| 010 Reforma - Ramírez | 25 / 25 | 0.00 | 0.99 | 19-25 |
| 256 Gómez Farías-Sadi Carnot | 2 / 18 | 0.99 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 17 / 17 | 0.01 | 0.99 | 6-16 |
| 086 Sullivan-Insurgentes | 2 / 7 | 0.97 | 0.04 | 0-3 |
| 113 General Prim-Versalles | 9 / 13 | 0.00 | 0.97 | 12-13 |
| 026 Reforma - Versalles | 10 / 11 | 0.00 | 0.96 | 7-11 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.95 | 0.10 | 0-4 |
| 012 Río Lerma - Villalongín | 11 / 11 | 0.14 | 0.95 | 2-11 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 115 (21/21) a 555 (0/26)
2. Llevar **15 bicis** de 117 (17/25) a 256 (2/18)
3. Llevar **12 bicis** de 010 (25/25) a 259 (14/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1160 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
