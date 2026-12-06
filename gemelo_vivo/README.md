# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 17:13 (hora de Ciudad de México).

## Último pronóstico: 06/12 17:13 a 18:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 1 / 27 | 0.82 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.72 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.67 | 23-32 |
| 031 Hamburgo - Insurgentes | 2 / 35 | 0.66 | 0.00 | 0-9 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.65 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.60 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 24 | 0.59 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 3 / 27 | 0.47 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 3 / 17 | 0.45 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.42 | 12-19 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (31/32) a 031 (2/35)
2. Llevar **8 bicis** de 260 (17/19) a 117 (1/27)
3. Llevar **6 bicis** de 270 (28/32) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1413 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
