# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 13:38 (hora de Ciudad de México).

## Último pronóstico: 27/12 13:38 a 14:38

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
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.97 | 5-11 |
| 041 Reforma - Av. de la Repúblic | 23 / 24 | 0.00 | 0.92 | 15-24 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.90 | 28-33 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.71 | 14-21 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.67 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 25 | 0.66 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.57 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.54 | 0.01 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.50 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 3 / 14 | 0.46 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 041 (23/24) a 010 (2/25)
2. Llevar **14 bicis** de 029 (32/33) a 259 (1/25)
3. Llevar **6 bicis** de 048 (11/11) a 012 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2883 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
