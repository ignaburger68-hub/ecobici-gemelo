# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 14:07 (hora de Ciudad de México).

## Último pronóstico: 27/12 14:06 a 15:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 30-33 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 6-11 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.90 | 16-21 |
| 041 Reforma - Av. de la Repúblic | 23 / 25 | 0.00 | 0.82 | 17-25 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.81 | 9-14 |
| 008 Reforma - General Prim | 1 / 15 | 0.77 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 22 / 28 | 0.00 | 0.48 | 19-28 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.45 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 24 / 30 | 0.00 | 0.43 | 23-30 |
| 118 Liverpool-Dinamarca | 3 / 19 | 0.34 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (33/33) a 008 (1/15)
2. Llevar **8 bicis** de 048 (11/11) a 263 (2/29)
3. Llevar **11 bicis** de 260 (20/21) a 031 (5/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2885 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
