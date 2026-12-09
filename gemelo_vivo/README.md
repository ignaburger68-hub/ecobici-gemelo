# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 06:02 (hora de Ciudad de México).

## Último pronóstico: 09/12 06:02 a 07:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 116 Londres-Roma | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.98 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.98 | 0.01 | 1-9 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.94 | 0.00 | 2-10 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.94 | 12-27 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.46 | 24-28 |
| 031 Hamburgo - Insurgentes | 1 / 29 | 0.45 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 555 (31/31) a 020 (0/18)
2. Llevar **7 bicis** de 256 (17/19) a 008 (0/14)
3. Llevar **8 bicis** de 450 (27/28) a 113 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1585 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
