# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/11/2026 12:26 (hora de Ciudad de México).

## Último pronóstico: 28/11 12:26 a 13:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.2 °C** · lluvia 0.7 mm/h · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.63** y las **devoluciones por 0.67** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 3 | 1.00 | 0.00 | 0-0 |
| 003 Reforma - Insurgentes | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 008 Reforma - General Prim | 0 / 5 | 1.00 | 0.00 | 0-0 |
| 020 Reforma- Río Támesis | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 031 Hamburgo - Insurgentes | 0 / 1 | 0.89 | 0.99 | 1-1 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.92 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 0 / 9 | 0.85 | 0.39 | 3-9 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.74 | 11-19 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.74 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (18/19) a 041 (1/31)
2. Llevar **8 bicis** de 029 (28/34) a 085 (0/14)
3. Llevar **7 bicis** de 107-108 (54/57) a 255 (1/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

821 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
