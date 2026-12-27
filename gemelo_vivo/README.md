# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 10:16 (hora de Ciudad de México).

## Último pronóstico: 27/12 10:16 a 11:16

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
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 0 / 34 | 0.99 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.99 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.94 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.94 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.74 | 5-11 |
| 116 Londres-Roma | 4 / 23 | 0.73 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 2 / 31 | 0.67 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 107-108 (27/58) a 029 (0/34)
2. Llevar **14 bicis** de 259 (22/27) a 260 (0/21)
3. Llevar **12 bicis** de 555 (28/35) a 020 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2869 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
