# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 06:13 (hora de Ciudad de México).

## Último pronóstico: 03/12 06:13 a 07:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.99 | 0.01 | 0-2 |
| 116 Londres-Roma | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 1-7 |
| 086 Sullivan-Insurgentes | 1 / 8 | 0.86 | 0.04 | 0-5 |
| 012 Río Lerma - Villalongín | 9 / 10 | 0.00 | 0.76 | 8-10 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.67 | 15-18 |
| 010 Reforma - Ramírez | 15 / 24 | 0.00 | 0.58 | 19-24 |
| 003 Reforma - Insurgentes | 25 / 26 | 0.00 | 0.49 | 24-26 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 010 (15/24) a 116 (0/21)
2. Llevar **4 bicis** de 012 (9/10) a 086 (1/8)
3. Llevar **5 bicis** de 048 (10/10) a 113 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1154 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.235 | 0.087 |
| Persistencia | 0.238 | 0.066 |
| Persistencia 0/1 | 0.238 | 0.066 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
