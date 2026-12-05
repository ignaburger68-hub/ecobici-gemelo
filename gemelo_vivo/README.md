# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 06:15 (hora de Ciudad de México).

## Último pronóstico: 05/12 06:15 a 07:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.7 °C** · sin lluvia · viento 0 km/h · día fin de semana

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
| 115 Roma-Dinamarca | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 107-108 Tolsa-Balderas | 23 / 23 | 0.00 | 0.99 | 20-23 |
| 010 Reforma - Ramírez | 0 / 26 | 0.97 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.42 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.39 | 0.00 | 0-2 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.38 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 1 / 27 | 0.25 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 14 | 0.22 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.20 | 0.00 | 1-5 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 107-108 (23/23) a 115 (0/27)
2. Llevar **5 bicis** de 048 (10/10) a 003 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1297 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
