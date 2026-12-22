# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 20:14 (hora de Ciudad de México).

## Último pronóstico: 21/12 20:14 a 21:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 31 / 31 | 0.00 | 1.00 | 26-31 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 1.00 | 14-18 |
| 112 Av. Morelos-Abraham González | 0 / 18 | 1.00 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 117 Londres-Nápoles | 0 / 30 | 0.98 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.87 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.84 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.76 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 041 (31/31) a 117 (0/30)
2. Llevar **12 bicis** de 260 (18/18) a 112 (0/18)
3. Llevar **11 bicis** de 086 (15/15) a 118 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2485 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.107 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
