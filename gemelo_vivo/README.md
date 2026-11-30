# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 22:39 (hora de Ciudad de México).

## Último pronóstico: 29/11 22:39 a 23:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 12-14 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.98 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 24 | 0.58 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.58 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 1 / 19 | 0.56 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.31 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 15 / 17 | 0.00 | 0.23 | 13-17 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.20 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 19 / 22 | 0.00 | 0.13 | 18-22 |
| 256 Gómez Farías-Sadi Carnot | 3 / 19 | 0.12 | 0.00 | 1-4 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (14/14) a 270 (0/31)
2. Llevar **8 bicis** de 260 (15/17) a 010 (1/24)
3. Llevar **6 bicis** de 259 (19/22) a 115 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

936 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
