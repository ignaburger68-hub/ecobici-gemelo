# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 19:04 (hora de Ciudad de México).

## Último pronóstico: 03/12 19:04 a 20:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 2 / 2 | 0.95 | 1.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 1.00 | 25-29 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.99 | 22-29 |
| 041 Reforma - Av. de la Repúblic | 27 / 28 | 0.00 | 0.98 | 23-28 |
| 450 Ramos Arizpe- Av México Teno | 24 / 27 | 0.00 | 0.97 | 25-27 |
| 048 Independencia - Azueta | 8 / 9 | 0.03 | 0.94 | 3-9 |
| 270 De la República-Ponciano Arr | 29 / 30 | 0.00 | 0.93 | 25-30 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.90 | 0.01 | 2-12 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (29/29) a 031 (5/27)
2. Llevar **8 bicis** de 260 (19/19) a 113 (2/10)
3. Llevar **12 bicis** de 450 (24/27) a 256 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1205 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.042 |
| Sin resincronizar | 0.225 | 0.091 |
| Persistencia | 0.229 | 0.074 |
| Persistencia 0/1 | 0.229 | 0.074 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
