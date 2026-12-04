# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 19:51 (hora de Ciudad de México).

## Último pronóstico: 03/12 19:51 a 20:51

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
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 555 Ribera de San Cosme - Insurg | 33 / 34 | 0.00 | 0.99 | 31-34 |
| 107-108 Tolsa-Balderas | 6 / 6 | 0.09 | 0.99 | 2-6 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 24 | 0.00 | 0.97 | 22-24 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.96 | 11-16 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.96 | 28-31 |
| 113 General Prim-Versalles | 0 / 11 | 0.96 | 0.01 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 27 / 28 | 0.00 | 0.92 | 23-28 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (33/34) a 114 (3/19)
2. Llevar **8 bicis** de 260 (20/20) a 113 (0/11)
3. Llevar **11 bicis** de 450 (30/30) a 263 (11/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1208 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
