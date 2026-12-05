# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 06:57 (hora de Ciudad de México).

## Último pronóstico: 05/12 06:57 a 07:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.0 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 107-108 Tolsa-Balderas | 22 / 22 | 0.00 | 0.99 | 17-22 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.97 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.59 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.56 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.45 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 1 / 27 | 0.38 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 1 / 27 | 0.36 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 2 / 31 | 0.36 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.33 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (10/10) a 270 (0/30)
2. Llevar **7 bicis** de 107-108 (22/22) a 041 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1298 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
