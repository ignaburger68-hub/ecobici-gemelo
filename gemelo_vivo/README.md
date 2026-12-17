# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 14:50 (hora de Ciudad de México).

## Último pronóstico: 17/12 14:50 a 15:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 10 | 0.03 | 0.98 | 4-10 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.96 | 7-14 |
| 008 Reforma - General Prim | 1 / 16 | 0.92 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.86 | 27-32 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.86 | 26-31 |
| 031 Hamburgo - Insurgentes | 33 / 34 | 0.00 | 0.85 | 28-34 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.83 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 15 | 0.74 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.67 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 117 (29/31) a 256 (0/21)
2. Llevar **11 bicis** de 031 (33/34) a 008 (1/16)
3. Llevar **8 bicis** de 029 (31/32) a 085 (2/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2177 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
