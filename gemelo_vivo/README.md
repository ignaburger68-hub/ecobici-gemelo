# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 22:04 (hora de Ciudad de México).

## Último pronóstico: 23/12 22:04 a 23:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 32-34 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 041 Reforma - Av. de la Repúblic | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.92 | 13-17 |
| 026 Reforma - Versalles | 2 / 15 | 0.70 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.58 | 7-11 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.56 | 15-19 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.53 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.38 | 12-16 |
| 113 General Prim-Versalles | 2 / 15 | 0.34 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 041 (31/31) a 026 (2/15)
2. Llevar **13 bicis** de 029 (34/34) a 112 (1/21)
3. Llevar **10 bicis** de 086 (16/17) a 113 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2635 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.184 | 0.108 |
| Persistencia | 0.179 | 0.096 |
| Persistencia 0/1 | 0.179 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
