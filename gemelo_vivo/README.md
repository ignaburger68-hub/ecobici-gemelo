# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 06:41 (hora de Ciudad de México).

## Último pronóstico: 03/12 06:41 a 07:41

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
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 8 | 0.99 | 0.01 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.98 | 0.06 | 0-3 |
| 010 Reforma - Ramírez | 19 / 24 | 0.00 | 0.81 | 18-24 |
| 116 Londres-Roma | 1 / 21 | 0.61 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 3 / 21 | 0.54 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 16 / 18 | 0.00 | 0.52 | 14-18 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.52 | 8-14 |
| 003 Reforma - Insurgentes | 24 / 26 | 0.00 | 0.44 | 22-26 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 010 (19/24) a 086 (0/8)
2. Llevar **6 bicis** de 012 (10/10) a 113 (0/13)
3. Llevar **9 bicis** de 020 (16/18) a 114 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1154 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
