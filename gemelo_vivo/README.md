# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 14:29 (hora de Ciudad de México).

## Último pronóstico: 20/12 14:29 a 15:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.03 | 0.98 | 4-10 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.96 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.85 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 15 | 0.83 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 24 | 0.82 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.81 | 26-31 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.77 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.76 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 2 / 32 | 0.73 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.68 | 11-17 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (30/31) a 041 (1/28)
2. Llevar **6 bicis** de 048 (10/10) a 010 (1/24)
3. Llevar **15 bicis** de 031 (34/36) a 555 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2390 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
