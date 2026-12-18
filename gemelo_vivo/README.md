# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 06:03 (hora de Ciudad de México).

## Último pronóstico: 18/12 06:03 a 07:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 18 | 1.00 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 25 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.41 | 12-19 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.39 | 25-30 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.35 | 9-13 |
| 256 Gómez Farías-Sadi Carnot | 20 / 22 | 0.00 | 0.25 | 14-21 |
| 118 Liverpool-Dinamarca | 13 / 17 | 0.00 | 0.19 | 12-17 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.18 | 8-13 |
| 008 Reforma - General Prim | 2 / 17 | 0.17 | 0.00 | 1-4 |
| 116 Londres-Roma | 3 / 22 | 0.15 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (18/19) a 020 (0/18)
2. Llevar **5 bicis** de 012 (10/13) a 115 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2215 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.192 | 0.097 |
| Persistencia 0/1 | 0.192 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
