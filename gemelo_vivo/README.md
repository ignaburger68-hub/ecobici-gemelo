# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 14:19 (hora de Ciudad de México).

## Último pronóstico: 29/11 14:19 a 15:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 28-33 |
| 048 Independencia - Azueta | 11 / 11 | 0.02 | 0.98 | 4-11 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.98 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.98 | 9-16 |
| 115 Roma-Dinamarca | 0 / 21 | 0.98 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.86 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 25 | 0.83 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.73 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.59 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (33/33) a 010 (1/25)
2. Llevar **9 bicis** de 260 (16/16) a 003 (1/30)
3. Llevar **6 bicis** de 048 (11/11) a 115 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

901 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
