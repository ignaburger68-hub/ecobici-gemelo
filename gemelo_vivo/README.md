# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 12:41 (hora de Ciudad de México).

## Último pronóstico: 28/12 12:41 a 13:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 28 | 0.98 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 23-30 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.74 | 5-10 |
| 008 Reforma - General Prim | 1 / 16 | 0.69 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.68 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.67 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.48 | 13-19 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.32 | 14-21 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 048 (9/10) a 086 (0/16)
2. Llevar **10 bicis** de 098 (30/30) a 256 (0/22)
3. Llevar **9 bicis** de 118 (17/19) a 270 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2951 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
