# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 09:19 (hora de Ciudad de México).

## Último pronóstico: 27/12 09:19 a 10:19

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
| 008 Reforma - General Prim | 0 / 16 | 1.00 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.96 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 2 / 33 | 0.84 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 3 / 36 | 0.72 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.61 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 13 / 14 | 0.01 | 0.59 | 5-13 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.59 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.58 | 4-11 |
| 010 Reforma - Ramírez | 4 / 26 | 0.51 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (33/35) a 041 (1/26)
2. Llevar **7 bicis** de 026 (13/14) a 008 (0/16)
3. Llevar **15 bicis** de 107-108 (27/58) a 029 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2865 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
