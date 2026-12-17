# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 10:03 (hora de Ciudad de México).

## Último pronóstico: 17/12 10:03 a 11:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 22 / 22 | 0.00 | 0.99 | 19-22 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 17-19 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.98 | 27-30 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.97 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.96 | 11-14 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.95 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (29/30) a 256 (0/22)
2. Llevar **13 bicis** de 118 (19/19) a 112 (0/22)
3. Llevar **11 bicis** de 113 (13/14) a 003 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2157 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.195 | 0.095 |
| Persistencia 0/1 | 0.195 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
