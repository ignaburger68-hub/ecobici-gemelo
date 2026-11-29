# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 14:33 (hora de Ciudad de México).

## Último pronóstico: 29/11 14:33 a 15:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.97 | 10-16 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.97 | 5-11 |
| 041 Reforma - Av. de la Repúblic | 29 / 29 | 0.00 | 0.96 | 20-29 |
| 115 Roma-Dinamarca | 0 / 20 | 0.95 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 23 / 25 | 0.00 | 0.74 | 19-25 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.72 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.70 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 27 / 31 | 0.00 | 0.52 | 22-31 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.47 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (33/33) a 115 (0/20)
2. Llevar **9 bicis** de 260 (16/16) a 255 (1/33)
3. Llevar **13 bicis** de 041 (29/29) a 263 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

902 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
