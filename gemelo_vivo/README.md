# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/11/2026 11:58 (hora de Ciudad de México).

## Último pronóstico: 28/11 11:58 a 12:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.2 °C** · lluvia 0.7 mm/h · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.61** y las **devoluciones por 0.68** (1,00 = sin efecto).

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
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.99 | 0.00 | 0-2 |
| 031 Hamburgo - Insurgentes | 0 / 1 | 0.90 | 0.99 | 1-1 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 13 | 0.87 | 0.16 | 4-13 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.78 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 3 / 32 | 0.69 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (17/19) a 041 (3/32)
2. Llevar **6 bicis** de 086 (13/15) a 255 (0/33)
3. Llevar **8 bicis** de 029 (26/34) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

819 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
