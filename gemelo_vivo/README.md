# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 12:40 (hora de Ciudad de México).

## Último pronóstico: 29/11 12:39 a 13:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 26 / 27 | 0.00 | 0.83 | 22-27 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.82 | 6-11 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.81 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 52 / 53 | 0.00 | 0.80 | 46-53 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.78 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.66 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 15 | 0.66 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 119 (26/27) a 010 (0/26)
2. Llevar **11 bicis** de 107-108 (52/53) a 115 (0/21)
3. Llevar **5 bicis** de 048 (10/11) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

894 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
