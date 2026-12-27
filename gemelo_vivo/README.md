# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 10:02 (hora de Ciudad de México).

## Último pronóstico: 27/12 10:02 a 11:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.4 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 0 / 34 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 4 / 26 | 0.91 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 3 / 20 | 0.84 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 1 / 31 | 0.82 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 3 / 27 | 0.75 | 0.00 | 0-5 |
| 116 Londres-Roma | 5 / 22 | 0.71 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 3 / 36 | 0.68 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.66 | 5-11 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 107-108 (25/58) a 041 (4/26)
2. Llevar **16 bicis** de 259 (22/27) a 029 (0/34)
3. Llevar **11 bicis** de 555 (28/35) a 020 (3/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2868 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
