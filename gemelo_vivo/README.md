# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 21:29 (hora de Ciudad de México).

## Último pronóstico: 01/12 21:29 a 22:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 1.00 | 25-27 |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 0.98 | 24-30 |
| 008 Reforma - General Prim | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.95 | 13-17 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.95 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 21 / 22 | 0.00 | 0.94 | 20-22 |
| 029 Reforma - Bucareli | 28 / 29 | 0.00 | 0.93 | 23-29 |
| 012 Río Lerma - Villalongín | 1 / 10 | 0.82 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 25 / 27 | 0.00 | 0.81 | 21-27 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (30/30) a 020 (0/19)
2. Llevar **8 bicis** de 450 (27/27) a 086 (1/16)
3. Llevar **10 bicis** de 260 (16/17) a 118 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1073 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.237 | 0.081 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
