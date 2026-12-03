# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 18:51 (hora de Ciudad de México).

## Último pronóstico: 02/12 18:51 a 19:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 555 Ribera de San Cosme - Insurg | 25 / 25 | 0.00 | 1.00 | 20-25 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 1.00 | 12-14 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 23 | 0.00 | 1.00 | 21-23 |
| 270 De la República-Ponciano Arr | 22 / 22 | 0.00 | 1.00 | 17-22 |
| 020 Reforma- Río Támesis | 0 / 16 | 0.99 | 0.00 | 1-9 |
| 029 Reforma - Bucareli | 24 / 28 | 0.00 | 0.96 | 24-28 |
| 008 Reforma - General Prim | 1 / 13 | 0.94 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 20 / 25 | 0.00 | 0.91 | 20-25 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.84 | 24-28 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (25/25) a 031 (3/27)
2. Llevar **14 bicis** de 450 (28/28) a 020 (0/16)
3. Llevar **13 bicis** de 260 (13/14) a 115 (3/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1133 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.237 | 0.084 |
| Persistencia | 0.240 | 0.063 |
| Persistencia 0/1 | 0.240 | 0.063 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
