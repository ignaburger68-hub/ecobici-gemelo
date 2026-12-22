# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 20:45 (hora de Ciudad de México).

## Último pronóstico: 21/12 20:45 a 21:45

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
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.97 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 1 / 30 | 0.91 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.01 | 0.72 | 7-15 |
| 010 Reforma - Ramírez | 3 / 25 | 0.72 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.70 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 4 / 28 | 0.48 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 3 / 18 | 0.46 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 26 / 30 | 0.00 | 0.43 | 22-30 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (26/30) a 115 (0/23)
2. Llevar **7 bicis** de 086 (14/15) a 117 (1/30)
3. Llevar **13 bicis** de 041 (26/31) a 010 (3/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2487 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
