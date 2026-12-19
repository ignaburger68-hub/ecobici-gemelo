# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 13:57 (hora de Ciudad de México).

## Último pronóstico: 19/12 13:57 a 14:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-9 |
| 010 Reforma - Ramírez | 0 / 27 | 0.97 | 0.00 | 0-8 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.95 | 0.00 | 1-9 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.89 | 23-28 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.87 | 15-20 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.87 | 6-11 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.81 | 23-27 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.79 | 27-31 |
| 031 Hamburgo - Insurgentes | 34 / 36 | 0.00 | 0.76 | 29-36 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 119 (27/28) a 010 (0/27)
2. Llevar **7 bicis** de 113 (15/15) a 086 (0/16)
3. Llevar **11 bicis** de 031 (34/36) a 112 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2317 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
