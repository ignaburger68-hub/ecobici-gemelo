# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 08:56 (hora de Ciudad de México).

## Último pronóstico: 19/12 08:56 a 09:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.99 | 24-27 |
| 041 Reforma - Av. de la Repúblic | 25 / 27 | 0.00 | 0.73 | 20-27 |
| 118 Liverpool-Dinamarca | 14 / 16 | 0.00 | 0.64 | 12-16 |
| 270 De la República-Ponciano Arr | 29 / 31 | 0.00 | 0.64 | 23-31 |
| 107-108 Tolsa-Balderas | 2 / 59 | 0.58 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.52 | 5-10 |
| 031 Hamburgo - Insurgentes | 26 / 30 | 0.00 | 0.38 | 23-30 |
| 008 Reforma - General Prim | 3 / 15 | 0.24 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 7 / 11 | 0.01 | 0.21 | 4-10 |
| 010 Reforma - Ramírez | 3 / 22 | 0.17 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 041 (25/27) a 107-108 (2/59)
2. Llevar **7 bicis** de 270 (29/31) a 008 (3/15)
3. Llevar **6 bicis** de 118 (14/16) a 010 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2296 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
