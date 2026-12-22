# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 20:31 (hora de Ciudad de México).

## Último pronóstico: 21/12 20:31 a 21:31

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
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 1 / 30 | 0.96 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 23 | 0.93 | 0.00 | 0-3 |
| 116 Londres-Roma | 1 / 21 | 0.88 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.84 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 24 | 0.79 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.71 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 4 / 24 | 0.70 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 25 / 28 | 0.00 | 0.54 | 21-28 |
| 112 Av. Morelos-Abraham González | 2 / 18 | 0.46 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (25/28) a 117 (1/30)
2. Llevar **13 bicis** de 041 (26/30) a 115 (1/23)
3. Llevar **7 bicis** de 260 (10/18) a 010 (4/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2486 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
