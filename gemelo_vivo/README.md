# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 21:41 (hora de Ciudad de México).

## Último pronóstico: 02/12 21:41 a 22:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 1.00 | 25-27 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 23-27 |
| 260 Av. Juárez-Balderas | 14 / 14 | 0.00 | 0.99 | 9-14 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 6-9 |
| 555 Ribera de San Cosme - Insurg | 26 / 26 | 0.00 | 0.98 | 20-26 |
| 117 Londres-Nápoles | 1 / 26 | 0.97 | 0.00 | 0-1 |
| 116 Londres-Roma | 0 / 21 | 0.96 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.84 | 23-25 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.83 | 27-32 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (26/26) a 117 (1/26)
2. Llevar **11 bicis** de 098 (27/27) a 116 (0/21)
3. Llevar **12 bicis** de 450 (29/29) a 118 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1145 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.236 | 0.086 |
| Persistencia | 0.240 | 0.064 |
| Persistencia 0/1 | 0.240 | 0.064 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
