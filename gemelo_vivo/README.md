# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 21:02 (hora de Ciudad de México).

## Último pronóstico: 16/12 21:01 a 22:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 115 Roma-Dinamarca | 1 / 21 | 0.99 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.98 | 5-9 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.97 | 26-29 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.95 | 15-21 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.90 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 18 | 0.88 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 2 / 14 | 0.85 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 3 / 28 | 0.77 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 098 (30/30) a 115 (1/21)
2. Llevar **11 bicis** de 260 (21/21) a 008 (0/15)
3. Llevar **14 bicis** de 029 (30/32) a 112 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2131 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.050 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.196 | 0.095 |
| Persistencia 0/1 | 0.196 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
