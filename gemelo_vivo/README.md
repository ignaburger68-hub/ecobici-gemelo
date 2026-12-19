# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 12:46 (hora de Ciudad de México).

## Último pronóstico: 19/12 12:46 a 13:46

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
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.87 | 25-28 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.83 | 23-28 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.73 | 10-13 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.68 | 15-21 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.66 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 29 / 32 | 0.00 | 0.57 | 25-32 |
| 107-108 Tolsa-Balderas | 2 / 57 | 0.53 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.51 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 2 / 14 | 0.41 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (27/28) a 010 (0/25)
2. Llevar **16 bicis** de 119 (27/28) a 107-108 (2/57)
3. Llevar **10 bicis** de 260 (19/21) a 256 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2312 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
