# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 22:10 (hora de Ciudad de México).

## Último pronóstico: 21/12 22:10 a 23:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 25 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 30 / 31 | 0.00 | 0.90 | 28-31 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.83 | 11-16 |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 0.82 | 25-30 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.79 | 28-32 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.63 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.62 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.56 | 25-30 |
| 026 Reforma - Versalles | 3 / 15 | 0.52 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 2 / 17 | 0.42 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 041 (30/31) a 115 (0/25)
2. Llevar **10 bicis** de 555 (29/30) a 026 (3/15)
3. Llevar **8 bicis** de 086 (15/16) a 118 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2493 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.107 |
| Persistencia | 0.186 | 0.096 |
| Persistencia 0/1 | 0.186 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
