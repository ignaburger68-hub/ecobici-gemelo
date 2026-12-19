# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 12:03 (hora de Ciudad de México).

## Último pronóstico: 19/12 12:03 a 13:03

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
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.98 | 8-13 |
| 010 Reforma - Ramírez | 2 / 25 | 0.82 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 30 / 31 | 0.00 | 0.81 | 25-31 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.78 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.69 | 23-27 |
| 026 Reforma - Versalles | 11 / 13 | 0.03 | 0.56 | 4-13 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.54 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 2 / 10 | 0.43 | 0.04 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 25 / 28 | 0.00 | 0.39 | 22-28 |
| 008 Reforma - General Prim | 5 / 14 | 0.24 | 0.01 | 0-9 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (30/31) a 010 (2/25)
2. Llevar **6 bicis** de 113 (13/13) a 256 (1/23)
3. Llevar **9 bicis** de 259 (26/27) a 112 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2309 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
