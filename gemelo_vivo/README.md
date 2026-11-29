# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/11/2026 21:43 (hora de Ciudad de México).

## Último pronóstico: 28/11 21:43 a 22:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · lluvia 2.8 mm/h · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.55** y las **devoluciones por 0.68** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | moderada (1-4 mm/h) | 0.797 | 0.897 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 3 | 1.00 | 0.00 | 0-0 |
| 003 Reforma - Insurgentes | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 008 Reforma - General Prim | 0 / 5 | 1.00 | 0.00 | 0-0 |
| 020 Reforma- Río Támesis | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 18-21 |
| 270 De la República-Ponciano Arr | 0 / 5 | 0.94 | 0.27 | 1-5 |
| 031 Hamburgo - Insurgentes | 33 / 34 | 0.00 | 0.76 | 30-34 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.34 | 12-15 |
| 115 Roma-Dinamarca | 20 / 23 | 0.00 | 0.21 | 17-23 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (21/21) a 259 (0/24)
2. Llevar **9 bicis** de 031 (33/34) a 256 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

860 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
