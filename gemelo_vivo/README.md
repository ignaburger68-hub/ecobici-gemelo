# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 10:02 (hora de Ciudad de México).

## Último pronóstico: 03/12 10:01 a 11:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.5 °C** · sin lluvia · viento 4 km/h · día hábil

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
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 086 Sullivan-Insurgentes | 0 / 17 | 1.00 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 27 / 27 | 0.00 | 1.00 | 23-27 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.99 | 10-13 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 9-12 |
| 010 Reforma - Ramírez | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.97 | 0.18 | 0-4 |
| 008 Reforma - General Prim | 14 / 14 | 0.00 | 0.95 | 8-14 |
| 031 Hamburgo - Insurgentes | 27 / 28 | 0.00 | 0.92 | 24-28 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (27/27) a 086 (0/17)
2. Llevar **13 bicis** de 113 (14/14) a 041 (1/30)
3. Llevar **16 bicis** de 118 (17/17) a 255 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1167 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.040 |
| Sin resincronizar | 0.232 | 0.087 |
| Persistencia | 0.236 | 0.068 |
| Persistencia 0/1 | 0.236 | 0.068 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
