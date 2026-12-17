# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 20:05 (hora de Ciudad de México).

## Último pronóstico: 16/12 20:04 a 21:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 1.00 | 23-29 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 29-34 |
| 041 Reforma - Av. de la Repúblic | 29 / 29 | 0.00 | 0.99 | 22-29 |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 0.99 | 23-27 |
| 115 Roma-Dinamarca | 0 / 21 | 0.98 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.98 | 26-31 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.92 | 8-10 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.91 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.91 | 17-21 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (34/34) a 115 (0/21)
2. Llevar **15 bicis** de 041 (29/29) a 112 (1/21)
3. Llevar **11 bicis** de 270 (29/29) a 008 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2127 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.094 |
| Persistencia 0/1 | 0.197 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
