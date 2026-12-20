# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 23:44 (hora de Ciudad de México).

## Último pronóstico: 19/12 22:48 a 23:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.99 | 27-31 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.98 | 12-15 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.72 | 15-19 |
| 010 Reforma - Ramírez | 1 / 27 | 0.58 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.58 | 7-10 |
| 026 Reforma - Versalles | 2 / 15 | 0.40 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.00 | 0.32 | 13-17 |
| 020 Reforma- Río Támesis | 4 / 19 | 0.12 | 0.00 | 1-6 |
| 031 Hamburgo - Insurgentes | 4 / 36 | 0.10 | 0.00 | 2-9 |
| 107-108 Tolsa-Balderas | 4 / 58 | 0.07 | 0.00 | 3-11 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 270 (31/31) a 010 (1/27)
2. Llevar **8 bicis** de 260 (18/19) a 026 (2/15)
3. Llevar **8 bicis** de 008 (15/15) a 020 (4/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2358 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
