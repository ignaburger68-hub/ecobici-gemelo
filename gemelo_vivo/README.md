# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 19:32 (hora de Ciudad de México).

## Último pronóstico: 03/12 19:32 a 20:32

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
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 107-108 Tolsa-Balderas | 10 / 10 | 0.00 | 1.00 | 7-10 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.99 | 21-30 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.99 | 7-10 |
| 555 Ribera de San Cosme - Insurg | 29 / 31 | 0.00 | 0.98 | 29-31 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.97 | 18-20 |
| 118 Liverpool-Dinamarca | 0 / 15 | 0.96 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 24 | 0.00 | 0.95 | 22-24 |
| 041 Reforma - Av. de la Repúblic | 26 / 27 | 0.00 | 0.94 | 22-27 |
| 450 Ramos Arizpe- Av México Teno | 25 / 27 | 0.00 | 0.93 | 25-27 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (29/31) a 114 (2/20)
2. Llevar **11 bicis** de 260 (17/20) a 118 (0/15)
3. Llevar **8 bicis** de 107-108 (10/10) a 113 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1207 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.042 |
| Sin resincronizar | 0.225 | 0.091 |
| Persistencia | 0.229 | 0.075 |
| Persistencia 0/1 | 0.229 | 0.075 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
