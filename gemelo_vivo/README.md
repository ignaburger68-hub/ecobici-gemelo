# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 06:19 (hora de Ciudad de México).

## Último pronóstico: 19/12 06:19 a 07:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.2 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.99 | 29-31 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 113 General Prim-Versalles | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.99 | 24-27 |
| 010 Reforma - Ramírez | 0 / 22 | 0.97 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.65 | 20-22 |
| 041 Reforma - Av. de la Repúblic | 27 / 29 | 0.00 | 0.49 | 26-29 |
| 270 De la República-Ponciano Arr | 25 / 30 | 0.00 | 0.46 | 25-30 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.12 | 14-19 |
| 119 Turín-Abraham González | 24 / 27 | 0.00 | 0.07 | 22-26 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 029 (31/31) a 010 (0/22)
2. Llevar **7 bicis** de 270 (25/30) a 113 (0/11)
3. Llevar **8 bicis** de 112 (21/22) a 116 (4/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2287 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
