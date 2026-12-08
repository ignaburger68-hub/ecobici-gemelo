# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 08:11 (hora de Ciudad de México).

## Último pronóstico: 08/12 08:10 a 09:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.94 | 11-14 |
| 003 Reforma - Insurgentes | 3 / 31 | 0.76 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.71 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 11 / 32 | 0.63 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 11 / 22 | 0.58 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 9 / 31 | 0.57 | 0.00 | 0-8 |
| 113 General Prim-Versalles | 5 / 15 | 0.00 | 0.56 | 9-15 |
| 115 Roma-Dinamarca | 17 / 27 | 0.00 | 0.49 | 18-27 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.14 | 0.44 | 2-13 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 118 (19/19) a 555 (11/32)
2. Llevar **10 bicis** de 026 (13/14) a 270 (9/31)
3. Llevar **14 bicis** de 115 (17/27) a 003 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1519 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.044 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
