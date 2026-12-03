# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 09:33 (hora de Ciudad de México).

## Último pronóstico: 03/12 09:33 a 10:33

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
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 117 Londres-Nápoles | 27 / 27 | 0.00 | 1.00 | 26-27 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 15-17 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 1.00 | 9-12 |
| 010 Reforma - Ramírez | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.98 | 0.21 | 0-4 |
| 031 Hamburgo - Insurgentes | 27 / 29 | 0.00 | 0.95 | 24-29 |
| 116 Londres-Roma | 17 / 18 | 0.00 | 0.94 | 13-18 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.93 | 28-33 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.93 | 11-13 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (27/27) a 041 (1/30)
2. Llevar **12 bicis** de 113 (14/14) a 086 (2/17)
3. Llevar **13 bicis** de 118 (17/17) a 119 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1165 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
