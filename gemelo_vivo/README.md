# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 22:43 (hora de Ciudad de México).

## Último pronóstico: 08/12 22:43 a 23:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.7 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 16 | 1.00 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 17 | 1.00 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.00 | 0-1 |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 0 / 12 | 0.99 | 0.00 | 0-1 |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-2 |
| 116 Londres-Roma | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.98 | 25-28 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.97 | 24-31 |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 0.97 | 23-29 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (31/31) a 020 (0/17)
2. Llevar **17 bicis** de 450 (28/28) a 031 (2/29)
3. Llevar **12 bicis** de 270 (29/29) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1580 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.096 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
