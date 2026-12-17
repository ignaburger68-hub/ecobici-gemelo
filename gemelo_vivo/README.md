# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 14:07 (hora de Ciudad de México).

## Último pronóstico: 17/12 14:07 a 15:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 14 | 0.01 | 0.96 | 6-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.95 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.94 | 12-20 |
| 260 Av. Juárez-Balderas | 0 / 18 | 0.92 | 0.01 | 1-10 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.82 | 0.01 | 0-6 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.77 | 22-27 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.77 | 0.01 | 1-9 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 119 (25/27) a 012 (0/12)
2. Llevar **11 bicis** de 117 (28/31) a 008 (0/16)
3. Llevar **7 bicis** de 113 (14/14) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2174 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
