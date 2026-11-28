# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/11/2026 13:52 (hora de Ciudad de México).

## Último pronóstico: 28/11 13:51 a 14:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.1 °C** · lluvia 1.8 mm/h · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.56** y las **devoluciones por 0.68** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | moderada (1-4 mm/h) | 0.797 | 0.897 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 3 | 1.00 | 0.00 | 0-0 |
| 003 Reforma - Insurgentes | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 008 Reforma - General Prim | 0 / 5 | 1.00 | 0.00 | 0-0 |
| 020 Reforma- Río Támesis | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 031 Hamburgo - Insurgentes | 0 / 2 | 0.86 | 0.99 | 2-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 43 / 43 | 0.00 | 0.97 | 37-43 |
| 270 De la República-Ponciano Arr | 0 / 8 | 0.85 | 0.64 | 4-8 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.80 | 14-19 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.78 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 107-108 (43/43) a 041 (1/31)
2. Llevar **9 bicis** de 260 (18/19) a 256 (0/22)
3. Llevar **7 bicis** de 086 (14/15) a 118 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

827 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
