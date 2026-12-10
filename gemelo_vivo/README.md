# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 09:26 (hora de Ciudad de México).

## Último pronóstico: 10/12 09:26 a 10:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 1.00 | 21-23 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 14-15 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.98 | 30-31 |
| 555 Ribera de San Cosme - Insurg | 0 / 32 | 0.98 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.96 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.95 | 23-26 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.94 | 17-19 |
| 119 Turín-Abraham González | 0 / 15 | 0.90 | 0.03 | 3-12 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.88 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (30/31) a 555 (0/32)
2. Llevar **17 bicis** de 114 (23/23) a 256 (1/21)
3. Llevar **13 bicis** de 113 (15/15) a 041 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1668 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.209 | 0.083 |
| Persistencia 0/1 | 0.209 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
