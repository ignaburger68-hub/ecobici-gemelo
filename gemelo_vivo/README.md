# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 07:43 (hora de Ciudad de México).

## Último pronóstico: 18/12 07:43 a 08:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 1.00 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.86 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 2 / 11 | 0.71 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 8 / 30 | 0.51 | 0.00 | 0-8 |
| 113 General Prim-Versalles | 8 / 14 | 0.00 | 0.39 | 8-14 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.14 | 0.36 | 0-11 |
| 256 Gómez Farías-Sadi Carnot | 12 / 21 | 0.35 | 0.00 | 0-9 |
| 115 Roma-Dinamarca | 2 / 25 | 0.28 | 0.00 | 1-11 |
| 450 Ramos Arizpe- Av México Teno | 19 / 29 | 0.23 | 0.00 | 0-12 |
| 008 Reforma - General Prim | 2 / 17 | 0.22 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 098 (20/26) a 086 (0/16)
2. Llevar **7 bicis** de 113 (8/14) a 020 (1/21)
3. Llevar **10 bicis** de 119 (22/28) a 041 (8/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2219 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.192 | 0.096 |
| Persistencia 0/1 | 0.192 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
