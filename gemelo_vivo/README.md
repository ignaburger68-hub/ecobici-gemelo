# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 08:59 (hora de Ciudad de México).

## Último pronóstico: 26/12 08:58 a 09:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.97 | 0.00 | 0-4 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.94 | 19-22 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.52 | 0.00 | 1-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.32 | 0.00 | 2-13 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.16 | 0.00 | 1-8 |
| 012 Río Lerma - Villalongín | 10 / 15 | 0.00 | 0.16 | 8-14 |
| 260 Av. Juárez-Balderas | 3 / 20 | 0.08 | 0.00 | 2-11 |
| 085 Rosas Moreno - Sullivan | 10 / 14 | 0.00 | 0.07 | 7-13 |
| 048 Independencia - Azueta | 4 / 11 | 0.05 | 0.06 | 2-9 |
| 020 Reforma- Río Támesis | 5 / 22 | 0.05 | 0.01 | 3-13 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (21/22) a 114 (0/23)
2. Llevar **4 bicis** de 012 (10/15) a 256 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2793 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
