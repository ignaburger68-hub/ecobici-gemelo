# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 14:11 (hora de Ciudad de México).

## Último pronóstico: 19/12 14:11 a 15:11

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
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 15-20 |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 031 Hamburgo - Insurgentes | 36 / 36 | 0.00 | 0.98 | 29-36 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.94 | 0.01 | 0-8 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.88 | 26-31 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.83 | 5-11 |
| 107-108 Tolsa-Balderas | 1 / 59 | 0.80 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 1 / 27 | 0.79 | 0.00 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.77 | 22-27 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 031 (36/36) a 107-108 (1/59)
2. Llevar **11 bicis** de 260 (20/20) a 010 (1/27)
3. Llevar **7 bicis** de 113 (15/15) a 086 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2318 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
