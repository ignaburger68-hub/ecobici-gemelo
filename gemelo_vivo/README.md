# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 10:31 (hora de Ciudad de México).

## Último pronóstico: 27/12 10:30 a 11:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.94 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 24 | 0.91 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 1 / 35 | 0.89 | 0.00 | 0-5 |
| 116 Londres-Roma | 3 / 23 | 0.80 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 3 / 34 | 0.74 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.72 | 0.00 | 0-9 |
| 003 Reforma - Insurgentes | 2 / 26 | 0.69 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (29/35) a 010 (1/24)
2. Llevar **13 bicis** de 259 (21/26) a 112 (1/23)
3. Llevar **13 bicis** de 107-108 (26/58) a 115 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2870 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
