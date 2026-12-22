# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 21:13 (hora de Ciudad de México).

## Último pronóstico: 21/12 21:13 a 22:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.98 | 12-17 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.94 | 30-33 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.75 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 2 / 25 | 0.73 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.72 | 8-11 |
| 010 Reforma - Ramírez | 3 / 27 | 0.68 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 17 | 0.62 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 3 / 31 | 0.58 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.48 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (32/33) a 115 (2/25)
2. Llevar **16 bicis** de 270 (30/30) a 010 (3/27)
3. Llevar **10 bicis** de 086 (17/17) a 117 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2489 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
