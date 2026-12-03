# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 20:45 (hora de Ciudad de México).

## Último pronóstico: 02/12 20:44 a 21:44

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
| 118 Liverpool-Dinamarca | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 0.99 | 26-29 |
| 117 Londres-Nápoles | 0 / 26 | 0.99 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.98 | 6-9 |
| 260 Av. Juárez-Balderas | 14 / 14 | 0.01 | 0.97 | 7-14 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.91 | 25-28 |
| 086 Sullivan-Insurgentes | 12 / 13 | 0.03 | 0.86 | 4-12 |
| 031 Hamburgo - Insurgentes | 1 / 27 | 0.82 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.79 | 21-25 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 263 (27/27) a 117 (0/26)
2. Llevar **12 bicis** de 450 (29/29) a 115 (2/20)
3. Llevar **14 bicis** de 098 (27/28) a 031 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1141 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.237 | 0.085 |
| Persistencia | 0.240 | 0.064 |
| Persistencia 0/1 | 0.240 | 0.064 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
