# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/11/2026 11:15 (hora de Ciudad de México).

## Último pronóstico: 28/11 11:15 a 12:15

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
| 031 Hamburgo - Insurgentes | 0 / 1 | 0.95 | 0.98 | 1-1 |
| 270 De la República-Ponciano Arr | 0 / 11 | 0.88 | 0.27 | 4-11 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.59 | 15-21 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.39 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.34 | 8-13 |
| 029 Reforma - Bucareli | 28 / 35 | 0.00 | 0.29 | 26-35 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (17/21) a 255 (2/33)
2. Llevar **9 bicis** de 029 (28/35) a 041 (5/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

816 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
