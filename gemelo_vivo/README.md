# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 08:59 (hora de Ciudad de México).

## Último pronóstico: 14/12 08:59 a 09:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 1.00 | 0.00 | 0-1 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 1.00 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.99 | 11-14 |
| 048 Independencia - Azueta | 0 / 9 | 0.98 | 0.08 | 0-7 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.97 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.96 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.95 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (30/30) a 041 (1/29)
2. Llevar **12 bicis** de 113 (13/14) a 086 (1/15)
3. Llevar **14 bicis** de 114 (18/23) a 259 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1939 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.096 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
