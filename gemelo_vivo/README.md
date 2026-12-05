# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 08:08 (hora de Ciudad de México).

## Último pronóstico: 05/12 08:08 a 09:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 1 / 31 | 0.77 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.74 | 6-11 |
| 107-108 Tolsa-Balderas | 21 / 23 | 0.00 | 0.62 | 18-23 |
| 012 Río Lerma - Villalongín | 1 / 11 | 0.57 | 0.01 | 0-6 |
| 010 Reforma - Ramírez | 1 / 26 | 0.50 | 0.00 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.49 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 1 / 16 | 0.41 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 15 / 19 | 0.00 | 0.38 | 12-19 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.33 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.30 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 107-108 (21/23) a 003 (1/31)
2. Llevar **5 bicis** de 048 (10/11) a 041 (3/28)
3. Llevar **7 bicis** de 260 (15/19) a 010 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1303 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
