# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 21:26 (hora de Ciudad de México).

## Último pronóstico: 29/11 21:26 a 22:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.9 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 12-14 |
| 115 Roma-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.75 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.66 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 4 / 28 | 0.32 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 4 / 24 | 0.15 | 0.00 | 1-7 |
| 086 Sullivan-Insurgentes | 4 / 14 | 0.10 | 0.00 | 2-7 |
| 270 De la República-Ponciano Arr | 5 / 31 | 0.07 | 0.00 | 2-8 |
| 048 Independencia - Azueta | 4 / 10 | 0.07 | 0.01 | 1-7 |
| 116 Londres-Roma | 15 / 20 | 0.00 | 0.04 | 13-18 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/14) a 115 (0/19)
2. Llevar **8 bicis** de 116 (15/20) a 008 (1/17)
3. Llevar **6 bicis** de 259 (18/22) a 256 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

931 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
