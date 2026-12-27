# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 13:24 (hora de Ciudad de México).

## Último pronóstico: 27/12 13:24 a 14:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.98 | 27-32 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.88 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.79 | 13-21 |
| 008 Reforma - General Prim | 1 / 16 | 0.70 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.70 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.61 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.60 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 11 | 0.04 | 0.60 | 3-11 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (32/32) a 010 (0/26)
2. Llevar **9 bicis** de 260 (20/21) a 086 (1/16)
3. Llevar **6 bicis** de 041 (14/22) a 026 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2882 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
