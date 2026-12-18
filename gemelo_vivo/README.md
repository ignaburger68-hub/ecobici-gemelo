# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 17:30 (hora de Ciudad de México).

## Último pronóstico: 18/12 17:29 a 18:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 18-20 |
| 010 Reforma - Ramírez | 0 / 22 | 0.98 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 32 / 32 | 0.00 | 0.96 | 23-32 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.93 | 25-28 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.92 | 11-18 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.89 | 0.00 | 1-10 |
| 086 Sullivan-Insurgentes | 10 / 15 | 0.00 | 0.87 | 11-15 |
| 048 Independencia - Azueta | 8 / 10 | 0.01 | 0.82 | 6-10 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 27 | 0.00 | 0.82 | 23-27 |
| 270 De la República-Ponciano Arr | 21 / 30 | 0.00 | 0.80 | 26-30 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (20/20) a 010 (0/22)
2. Llevar **17 bicis** de 270 (21/30) a 263 (0/29)
3. Llevar **7 bicis** de 086 (10/15) a 026 (2/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2260 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.096 |
| Persistencia 0/1 | 0.189 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
