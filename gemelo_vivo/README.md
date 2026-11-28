# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/11/2026 10:47 (hora de Ciudad de México).

## Último pronóstico: 28/11 10:47 a 11:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.1 °C** · lluvia 1.0 mm/h · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.58** y las **devoluciones por 0.68** (1,00 = sin efecto).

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
| 031 Hamburgo - Insurgentes | 0 / 1 | 0.92 | 0.98 | 1-1 |
| 270 De la República-Ponciano Arr | 0 / 12 | 0.87 | 0.20 | 4-12 |
| 041 Reforma - Av. de la Repúblic | 3 / 32 | 0.51 | 0.00 | 1-11 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.49 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 16 / 21 | 0.00 | 0.37 | 13-21 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.16 | 8-14 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (16/21) a 041 (3/32)
2. Llevar **7 bicis** de 107-108 (53/57) a 255 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

814 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
