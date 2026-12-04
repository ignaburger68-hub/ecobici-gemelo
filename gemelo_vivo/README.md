# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 19:18 (hora de Ciudad de México).

## Último pronóstico: 03/12 19:18 a 20:18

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
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 1.00 | 20-28 |
| 107-108 Tolsa-Balderas | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 048 Independencia - Azueta | 9 / 9 | 0.03 | 0.99 | 5-9 |
| 041 Reforma - Av. de la Repúblic | 28 / 28 | 0.00 | 0.99 | 23-28 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 24 | 0.00 | 0.98 | 22-24 |
| 450 Ramos Arizpe- Av México Teno | 25 / 28 | 0.00 | 0.97 | 25-28 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.96 | 27-29 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.96 | 0.01 | 0-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (30/30) a 114 (4/19)
2. Llevar **12 bicis** de 260 (20/20) a 118 (1/15)
3. Llevar **12 bicis** de 029 (29/29) a 031 (4/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1206 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
