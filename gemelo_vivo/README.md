# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 22:19 (hora de Ciudad de México).

## Último pronóstico: 19/12 22:19 a 23:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.98 | 14-18 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.98 | 25-31 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.76 | 15-19 |
| 031 Hamburgo - Insurgentes | 1 / 36 | 0.74 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 25 | 0.69 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 3 / 15 | 0.30 | 0.00 | 0-6 |
| 107-108 Tolsa-Balderas | 3 / 58 | 0.28 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.20 | 0.01 | 1-9 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 270 (31/31) a 031 (1/36)
2. Llevar **6 bicis** de 048 (10/10) a 010 (1/25)
3. Llevar **7 bicis** de 008 (15/15) a 107-108 (3/58)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2352 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
