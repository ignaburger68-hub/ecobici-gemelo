# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 19:28 (hora de Ciudad de México).

## Último pronóstico: 20/12 19:28 a 20:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.93 | 11-15 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.91 | 27-33 |
| 041 Reforma - Av. de la Repúblic | 21 / 27 | 0.00 | 0.82 | 20-27 |
| 031 Hamburgo - Insurgentes | 29 / 35 | 0.00 | 0.76 | 30-35 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.74 | 27-31 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.73 | 0.00 | 0-4 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.70 | 17-22 |
| 008 Reforma - General Prim | 8 / 12 | 0.01 | 0.59 | 6-12 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.57 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 041 (21/27) a 256 (1/22)
2. Llevar **20 bicis** de 031 (29/35) a 255 (1/31)
3. Llevar **15 bicis** de 029 (32/33) a 263 (4/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2411 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
