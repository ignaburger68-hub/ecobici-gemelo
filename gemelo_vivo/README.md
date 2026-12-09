# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 06:46 (hora de Ciudad de México).

## Último pronóstico: 09/12 06:46 a 07:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 0 / 13 | 0.98 | 0.00 | 1-7 |
| 116 Londres-Roma | 0 / 18 | 0.97 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 22 | 0.93 | 0.00 | 1-8 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.89 | 0.00 | 4-18 |
| 086 Sullivan-Insurgentes | 4 / 11 | 0.71 | 0.02 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.69 | 0.00 | 1-7 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.63 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.61 | 20-27 |
| 031 Hamburgo - Insurgentes | 2 / 29 | 0.40 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 450 (27/28) a 086 (4/11)
2. Llevar **8 bicis** de 259 (19/22) a 116 (0/18)
3. Llevar **4 bicis** de 012 (8/12) a 008 (0/14)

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
