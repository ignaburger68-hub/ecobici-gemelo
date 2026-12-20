# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 18:58 (hora de Ciudad de México).

## Último pronóstico: 19/12 18:58 a 19:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 1 / 31 | 0.95 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 15 | 0.92 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.91 | 0.00 | 0-5 |
| 116 Londres-Roma | 22 / 22 | 0.01 | 0.90 | 10-20 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.83 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.82 | 0.00 | 0-8 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.81 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 2 / 31 | 0.66 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (26/31) a 029 (1/31)
2. Llevar **10 bicis** de 116 (22/22) a 010 (0/24)
3. Llevar **13 bicis** de 450 (22/29) a 041 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2338 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
