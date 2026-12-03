# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 20:59 (hora de Ciudad de México).

## Último pronóstico: 02/12 20:59 a 21:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 1.00 | 25-27 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 0.99 | 27-29 |
| 098 Emilio Dondé-Av. Balderas | 26 / 26 | 0.00 | 0.99 | 23-26 |
| 086 Sullivan-Insurgentes | 12 / 12 | 0.07 | 0.98 | 2-12 |
| 117 Londres-Nápoles | 0 / 26 | 0.95 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 20 | 0.94 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.91 | 27-32 |
| 118 Liverpool-Dinamarca | 1 / 17 | 0.81 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.79 | 6-9 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.79 | 22-25 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 263 (27/27) a 115 (1/20)
2. Llevar **14 bicis** de 450 (29/29) a 031 (2/27)
3. Llevar **14 bicis** de 270 (31/32) a 117 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1142 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.039 |
| Sin resincronizar | 0.237 | 0.086 |
| Persistencia | 0.240 | 0.064 |
| Persistencia 0/1 | 0.240 | 0.064 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
