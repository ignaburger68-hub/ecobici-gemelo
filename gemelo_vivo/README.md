# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 21:43 (hora de Ciudad de México).

## Último pronóstico: 01/12 21:43 a 22:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 114 Lucerna-Abraham González | 0 / 20 | 0.97 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.96 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.95 | 28-32 |
| 270 De la República-Ponciano Arr | 27 / 28 | 0.00 | 0.94 | 24-28 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.93 | 24-26 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.92 | 27-32 |
| 260 Av. Juárez-Balderas | 15 / 17 | 0.00 | 0.86 | 12-17 |
| 119 Turín-Abraham González | 20 / 22 | 0.00 | 0.81 | 19-22 |
| 113 General Prim-Versalles | 1 / 14 | 0.69 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (31/32) a 114 (0/20)
2. Llevar **12 bicis** de 450 (29/29) a 020 (0/19)
3. Llevar **9 bicis** de 270 (27/28) a 113 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1074 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
