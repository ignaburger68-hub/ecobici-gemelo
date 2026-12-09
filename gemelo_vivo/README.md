# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 07:00 (hora de Ciudad de México).

## Último pronóstico: 09/12 07:00 a 08:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 22 | 0.95 | 0.00 | 1-9 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.84 | 0.00 | 5-17 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.79 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.78 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 5 / 12 | 0.73 | 0.01 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.70 | 0.00 | 1-10 |
| 116 Londres-Roma | 1 / 18 | 0.68 | 0.00 | 1-8 |
| 031 Hamburgo - Insurgentes | 1 / 29 | 0.64 | 0.00 | 1-11 |
| 113 General Prim-Versalles | 1 / 13 | 0.50 | 0.02 | 1-9 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 259 (20/22) a 086 (5/12)
2. Llevar **9 bicis** de 450 (27/28) a 112 (1/20)
3. Llevar **8 bicis** de 098 (19/28) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1586 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
