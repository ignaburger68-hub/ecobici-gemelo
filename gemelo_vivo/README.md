# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 09:22 (hora de Ciudad de México).

## Último pronóstico: 08/12 09:22 a 10:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 107-108 Tolsa-Balderas | 0 / 58 | 1.00 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.98 | 11-16 |
| 555 Ribera de San Cosme - Insurg | 0 / 28 | 0.98 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 19 / 19 | 0.00 | 0.97 | 13-19 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.96 | 28-35 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.93 | 19-23 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 114 (20/23) a 107-108 (0/58)
2. Llevar **11 bicis** de 113 (14/14) a 555 (0/28)
3. Llevar **17 bicis** de 117 (26/31) a 270 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1524 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
