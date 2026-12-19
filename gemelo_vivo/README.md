# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 11:49 (hora de Ciudad de México).

## Último pronóstico: 19/12 11:49 a 12:49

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
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.98 | 7-12 |
| 010 Reforma - Ramírez | 2 / 25 | 0.78 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.73 | 21-28 |
| 026 Reforma - Versalles | 11 / 13 | 0.02 | 0.57 | 5-13 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.56 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 7 / 10 | 0.02 | 0.46 | 4-10 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.35 | 21-27 |
| 031 Hamburgo - Insurgentes | 29 / 33 | 0.00 | 0.33 | 24-33 |
| 008 Reforma - General Prim | 4 / 14 | 0.30 | 0.01 | 0-8 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 117 (28/29) a 010 (2/25)
2. Llevar **6 bicis** de 113 (12/12) a 112 (0/23)
3. Llevar **5 bicis** de 026 (11/13) a 256 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2308 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
