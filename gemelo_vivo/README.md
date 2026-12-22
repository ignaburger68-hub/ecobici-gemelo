# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 20:00 (hora de Ciudad de México).

## Último pronóstico: 21/12 20:00 a 21:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 15-19 |
| 041 Reforma - Av. de la Repúblic | 31 / 31 | 0.00 | 0.99 | 26-31 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.98 | 25-29 |
| 113 General Prim-Versalles | 0 / 12 | 0.96 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.93 | 10-15 |
| 112 Av. Morelos-Abraham González | 1 / 18 | 0.87 | 0.00 | 1-8 |
| 117 Londres-Nápoles | 1 / 29 | 0.84 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.74 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 041 (31/31) a 117 (1/29)
2. Llevar **14 bicis** de 260 (19/19) a 114 (0/19)
3. Llevar **12 bicis** de 029 (29/29) a 118 (2/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2484 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.189 | 0.107 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
