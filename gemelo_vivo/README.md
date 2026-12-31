# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 13:28 (hora de Ciudad de México).

## Último pronóstico: 31/12 13:28 a 14:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 2 km/h · día hábil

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
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.01 | 0-5 |
| 116 Londres-Roma | 1 / 22 | 0.92 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.86 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 22 | 0.76 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.72 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 2 / 14 | 0.57 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 4 / 35 | 0.44 | 0.00 | 1-11 |
| 012 Río Lerma - Villalongín | 11 / 14 | 0.00 | 0.40 | 7-14 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (11/14) a 010 (0/25)
2. Llevar **12 bicis** de 031 (22/35) a 116 (1/22)
3. Llevar **9 bicis** de 119 (17/27) a 086 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3168 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
