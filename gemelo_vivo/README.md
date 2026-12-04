# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 20:20 (hora de Ciudad de México).

## Último pronóstico: 03/12 20:20 a 21:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 17-21 |
| 107-108 Tolsa-Balderas | 9 / 9 | 0.00 | 1.00 | 6-9 |
| 555 Ribera de San Cosme - Insurg | 33 / 35 | 0.00 | 0.99 | 29-35 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.98 | 31-34 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.94 | 23-26 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.88 | 8-11 |
| 003 Reforma - Insurgentes | 28 / 31 | 0.00 | 0.79 | 25-31 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (31/31) a 114 (6/23)
2. Llevar **12 bicis** de 555 (33/35) a 115 (8/24)
3. Llevar **9 bicis** de 450 (31/31) a 113 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1210 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.042 |
| Sin resincronizar | 0.224 | 0.091 |
| Persistencia | 0.228 | 0.075 |
| Persistencia 0/1 | 0.228 | 0.075 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
