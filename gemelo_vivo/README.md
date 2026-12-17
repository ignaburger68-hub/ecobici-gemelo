# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 15:19 (hora de Ciudad de México).

## Último pronóstico: 17/12 15:19 a 16:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.98 | 28-31 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.97 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.94 | 28-33 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.85 | 5-9 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.84 | 18-21 |
| 008 Reforma - General Prim | 1 / 16 | 0.81 | 0.00 | 0-5 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.77 | 18-23 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.73 | 24-31 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.65 | 20-28 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.56 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 029 (30/31) a 270 (0/30)
2. Llevar **11 bicis** de 031 (32/33) a 008 (1/16)
3. Llevar **11 bicis** de 114 (20/21) a 010 (4/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2179 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
