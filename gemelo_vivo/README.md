# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 17:15 (hora de Ciudad de México).

## Último pronóstico: 17/12 17:14 a 18:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 1.00 | 24-27 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 13-16 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.99 | 17-22 |
| 010 Reforma - Ramírez | 1 / 27 | 0.92 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.77 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.72 | 15-21 |
| 012 Río Lerma - Villalongín | 9 / 11 | 0.13 | 0.65 | 1-10 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.62 | 20-27 |
| 115 Roma-Dinamarca | 5 / 25 | 0.61 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 086 (16/16) a 010 (1/27)
2. Llevar **16 bicis** de 029 (31/31) a 115 (5/25)
3. Llevar **12 bicis** de 450 (27/27) a 020 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2187 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.196 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
