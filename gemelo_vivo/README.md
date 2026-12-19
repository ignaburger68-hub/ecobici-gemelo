# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 12:17 (hora de Ciudad de México).

## Último pronóstico: 19/12 12:17 a 13:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 25 | 0.94 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 1 / 56 | 0.79 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.74 | 23-28 |
| 008 Reforma - General Prim | 2 / 14 | 0.68 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.59 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 11 / 13 | 0.02 | 0.45 | 4-13 |
| 048 Independencia - Azueta | 3 / 10 | 0.33 | 0.03 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.33 | 21-27 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.30 | 7-13 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 098 (27/28) a 010 (1/25)
2. Llevar **12 bicis** de 259 (25/27) a 256 (0/22)
3. Llevar **11 bicis** de 031 (26/31) a 107-108 (1/56)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2310 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
