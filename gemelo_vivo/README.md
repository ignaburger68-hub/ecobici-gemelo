# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 21:33 (hora de Ciudad de México).

## Último pronóstico: 17/12 21:33 a 22:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 0.99** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 6-9 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 0.98 | 6-10 |
| 116 Londres-Roma | 23 / 23 | 0.00 | 0.98 | 17-23 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 1-6 |
| 026 Reforma - Versalles | 0 / 15 | 0.97 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.92 | 11-16 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 270 (30/30) a 115 (3/24)
2. Llevar **11 bicis** de 450 (31/31) a 008 (0/16)
3. Llevar **10 bicis** de 260 (19/19) a 026 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2205 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.195 | 0.105 |
| Persistencia | 0.193 | 0.096 |
| Persistencia 0/1 | 0.193 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
