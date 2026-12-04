# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 20:06 (hora de Ciudad de México).

## Último pronóstico: 03/12 20:06 a 21:06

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
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 30-31 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 17-21 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 107-108 Tolsa-Balderas | 10 / 10 | 0.01 | 0.99 | 6-10 |
| 041 Reforma - Av. de la Repúblic | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 555 Ribera de San Cosme - Insurg | 32 / 34 | 0.00 | 0.98 | 28-34 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.98 | 31-32 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 30-33 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.96 | 28-30 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.95 | 12-16 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (32/34) a 114 (6/20)
2. Llevar **11 bicis** de 270 (31/32) a 263 (13/29)
3. Llevar **8 bicis** de 450 (31/31) a 113 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1209 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.042 |
| Sin resincronizar | 0.225 | 0.091 |
| Persistencia | 0.228 | 0.075 |
| Persistencia 0/1 | 0.228 | 0.075 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
