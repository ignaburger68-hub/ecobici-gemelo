# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 13:52 (hora de Ciudad de México).

## Último pronóstico: 27/12 13:52 a 14:52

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 29-33 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 5-11 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.97 | 15-21 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.97 | 17-25 |
| 450 Ramos Arizpe- Av México Teno | 27 / 30 | 0.00 | 0.66 | 23-30 |
| 008 Reforma - General Prim | 2 / 16 | 0.56 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.50 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 4 / 25 | 0.36 | 0.00 | 0-8 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.35 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 21 / 28 | 0.00 | 0.35 | 17-27 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 041 (25/25) a 003 (4/25)
2. Llevar **19 bicis** de 029 (33/33) a 263 (2/29)
3. Llevar **9 bicis** de 260 (21/21) a 008 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2884 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
