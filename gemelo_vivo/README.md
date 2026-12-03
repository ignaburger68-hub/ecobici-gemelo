# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 07:09 (hora de Ciudad de México).

## Último pronóstico: 03/12 07:09 a 08:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.06 | 0.99 | 2-9 |
| 003 Reforma - Insurgentes | 25 / 25 | 0.00 | 0.99 | 20-25 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.98 | 0.14 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 8 | 0.97 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 13 | 0.95 | 0.01 | 1-8 |
| 114 Lucerna-Abraham González | 1 / 21 | 0.87 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 23 / 24 | 0.00 | 0.83 | 12-23 |
| 020 Reforma- Río Támesis | 16 / 18 | 0.00 | 0.77 | 14-18 |
| 112 Av. Morelos-Abraham González | 18 / 19 | 0.00 | 0.70 | 13-18 |
| 260 Av. Juárez-Balderas | 7 / 12 | 0.61 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 020 (16/18) a 086 (2/8)
2. Llevar **9 bicis** de 010 (23/24) a 114 (1/21)
3. Llevar **11 bicis** de 003 (25/25) a 555 (9/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1155 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.235 | 0.087 |
| Persistencia | 0.238 | 0.066 |
| Persistencia 0/1 | 0.238 | 0.066 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
