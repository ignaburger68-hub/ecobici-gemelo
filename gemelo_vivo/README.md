# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 11:51 (hora de Ciudad de México).

## Último pronóstico: 20/12 11:51 a 12:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 0.97 | 10-17 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.94 | 0.00 | 0-12 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.76 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 12 | 0.76 | 0.01 | 0-6 |
| 048 Independencia - Azueta | 8 / 10 | 0.01 | 0.67 | 5-10 |
| 026 Reforma - Versalles | 2 / 14 | 0.66 | 0.01 | 0-7 |
| 008 Reforma - General Prim | 2 / 13 | 0.61 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (17/17) a 041 (0/29)
2. Llevar **14 bicis** de 270 (26/30) a 010 (0/25)
3. Llevar **5 bicis** de 048 (8/10) a 003 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2379 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
