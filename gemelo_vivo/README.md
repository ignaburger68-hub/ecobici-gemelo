# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 09:43 (hora de Ciudad de México).

## Último pronóstico: 21/12 09:43 a 10:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.91 | 26-31 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.90 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.87 | 10-13 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 27 | 0.86 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 19 / 23 | 0.00 | 0.75 | 19-23 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.71 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.70 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.58 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.53 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 117 (29/31) a 086 (0/17)
2. Llevar **8 bicis** de 113 (11/13) a 270 (1/30)
3. Llevar **14 bicis** de 114 (19/23) a 259 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2441 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
