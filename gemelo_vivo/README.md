# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 22:28 (hora de Ciudad de México).

## Último pronóstico: 03/12 22:28 a 23:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.21 | 1.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 28-30 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 5-10 |
| 555 Ribera de San Cosme - Insurg | 35 / 35 | 0.00 | 0.97 | 30-35 |
| 270 De la República-Ponciano Arr | 29 / 30 | 0.00 | 0.79 | 26-30 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.71 | 22-25 |
| 010 Reforma - Ramírez | 2 / 23 | 0.71 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 1 / 13 | 0.68 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (35/35) a 118 (0/19)
2. Llevar **13 bicis** de 098 (30/30) a 010 (2/23)
3. Llevar **16 bicis** de 450 (31/31) a 031 (5/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1219 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.043 |
| Sin resincronizar | 0.223 | 0.092 |
| Persistencia | 0.226 | 0.076 |
| Persistencia 0/1 | 0.226 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
