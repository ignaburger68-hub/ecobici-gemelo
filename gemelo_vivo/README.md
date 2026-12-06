# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 21:16 (hora de Ciudad de México).

## Último pronóstico: 05/12 21:16 a 22:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 1 / 25 | 0.70 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.63 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 0.63 | 29-34 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.55 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.47 | 16-21 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.42 | 26-30 |
| 008 Reforma - General Prim | 3 / 17 | 0.29 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.18 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 7 / 11 | 0.00 | 0.09 | 5-10 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (32/34) a 041 (2/31)
2. Llevar **8 bicis** de 260 (19/21) a 010 (1/25)
3. Llevar **8 bicis** de 117 (28/30) a 263 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1358 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
