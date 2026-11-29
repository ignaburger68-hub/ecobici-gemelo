# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 16:28 (hora de Ciudad de México).

## Último pronóstico: 29/11 16:28 a 17:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.5 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.87** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 1.00 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.98 | 18-22 |
| 107-108 Tolsa-Balderas | 54 / 54 | 0.00 | 0.97 | 47-54 |
| 048 Independencia - Azueta | 10 / 10 | 0.03 | 0.96 | 3-10 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.96 | 11-18 |
| 115 Roma-Dinamarca | 1 / 19 | 0.89 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 107-108 (54/54) a 010 (0/24)
2. Llevar **8 bicis** de 119 (24/25) a 012 (0/11)
3. Llevar **9 bicis** de 260 (18/18) a 112 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

910 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
