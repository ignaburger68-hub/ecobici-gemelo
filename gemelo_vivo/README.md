# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 17:00 (hora de Ciudad de México).

## Último pronóstico: 17/12 17:00 a 18:00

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
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.99 | 29-32 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.99 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.96 | 15-21 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.92 | 13-16 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.87 | 18-23 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.81 | 4-9 |
| 119 Turín-Abraham González | 26 / 27 | 0.00 | 0.79 | 21-27 |
| 026 Reforma - Versalles | 2 / 15 | 0.70 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 2 / 16 | 0.66 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (32/32) a 020 (0/17)
2. Llevar **17 bicis** de 450 (29/29) a 010 (4/27)
3. Llevar **10 bicis** de 086 (12/16) a 008 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2186 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
