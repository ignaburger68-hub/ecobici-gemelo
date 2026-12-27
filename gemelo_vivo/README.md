# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 09:05 (hora de Ciudad de México).

## Último pronóstico: 27/12 09:05 a 10:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.4 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.97 | 7-14 |
| 008 Reforma - General Prim | 1 / 16 | 0.89 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.74 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.66 | 4-11 |
| 031 Hamburgo - Insurgentes | 3 / 36 | 0.64 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 33 / 35 | 0.00 | 0.53 | 26-35 |
| 010 Reforma - Ramírez | 3 / 26 | 0.51 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 5 / 33 | 0.51 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (33/35) a 041 (0/25)
2. Llevar **8 bicis** de 026 (14/14) a 008 (1/16)
3. Llevar **5 bicis** de 048 (10/11) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2864 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
