# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 09:35 (hora de Ciudad de México).

## Último pronóstico: 17/12 09:35 a 10:35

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
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 1.00 | 21-23 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 12-14 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.99 | 27-31 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.92 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.83 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 25 / 30 | 0.00 | 0.74 | 25-30 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 25 | 0.64 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 20 / 23 | 0.00 | 0.55 | 18-23 |
| 003 Reforma - Insurgentes | 4 / 28 | 0.51 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (23/23) a 086 (1/16)
2. Llevar **11 bicis** de 113 (14/14) a 256 (1/22)
3. Llevar **13 bicis** de 118 (19/19) a 259 (2/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2155 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
