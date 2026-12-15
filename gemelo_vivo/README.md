# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 10:59 (hora de Ciudad de México).

## Último pronóstico: 15/12 10:59 a 11:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 32 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 25 / 25 | 0.00 | 0.97 | 18-25 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.90 | 23-28 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.83 | 8-13 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 27 | 0.71 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.67 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.67 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 2 / 21 | 0.65 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (18/18) a 270 (0/32)
2. Llevar **18 bicis** de 117 (27/28) a 041 (0/27)
3. Llevar **7 bicis** de 113 (12/13) a 260 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2018 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
