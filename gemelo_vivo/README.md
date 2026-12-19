# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 11:35 (hora de Ciudad de México).

## Último pronóstico: 19/12 11:34 a 12:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.98 | 7-12 |
| 010 Reforma - Ramírez | 2 / 24 | 0.70 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 11 / 13 | 0.01 | 0.58 | 6-13 |
| 270 De la República-Ponciano Arr | 27 / 32 | 0.00 | 0.43 | 23-32 |
| 041 Reforma - Av. de la Repúblic | 23 / 30 | 0.00 | 0.43 | 17-30 |
| 117 Londres-Nápoles | 26 / 29 | 0.00 | 0.38 | 20-29 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.35 | 22-27 |
| 048 Independencia - Azueta | 6 / 10 | 0.02 | 0.34 | 3-10 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.33 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 041 (23/30) a 010 (2/24)
2. Llevar **6 bicis** de 113 (12/12) a 112 (0/22)
3. Llevar **12 bicis** de 270 (27/32) a 256 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2307 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
