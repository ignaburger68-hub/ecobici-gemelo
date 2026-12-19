# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 12:32 (hora de Ciudad de México).

## Último pronóstico: 19/12 12:31 a 13:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.68 | 23-27 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.67 | 9-13 |
| 031 Hamburgo - Insurgentes | 28 / 30 | 0.00 | 0.66 | 24-30 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.54 | 0.00 | 0-7 |
| 107-108 Tolsa-Balderas | 2 / 57 | 0.47 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.43 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 3 / 14 | 0.35 | 0.00 | 1-7 |
| 119 Turín-Abraham González | 24 / 28 | 0.00 | 0.34 | 21-28 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 098 (28/28) a 010 (0/25)
2. Llevar **12 bicis** de 031 (28/30) a 107-108 (2/57)
3. Llevar **8 bicis** de 259 (26/27) a 256 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2311 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
