# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 14:05 (hora de Ciudad de México).

## Último pronóstico: 29/11 14:05 a 15:05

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
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.97 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 11 / 11 | 0.03 | 0.97 | 4-11 |
| 115 Roma-Dinamarca | 0 / 21 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 14 / 15 | 0.00 | 0.76 | 8-15 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.61 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 25 | 0.59 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.50 | 0.02 | 0-7 |
| 031 Hamburgo - Insurgentes | 4 / 32 | 0.49 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (11/11) a 115 (0/21)
2. Llevar **7 bicis** de 260 (14/15) a 255 (0/33)
3. Llevar **9 bicis** de 259 (21/24) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

900 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
