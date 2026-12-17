# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 14:36 (hora de Ciudad de México).

## Último pronóstico: 17/12 14:36 a 15:36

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
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.97 | 27-34 |
| 113 General Prim-Versalles | 14 / 14 | 0.01 | 0.95 | 6-14 |
| 008 Reforma - General Prim | 1 / 16 | 0.89 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.84 | 24-31 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.80 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 14 | 0.78 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.77 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.72 | 25-31 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.65 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.56 | 12-20 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 031 (34/34) a 008 (1/16)
2. Llevar **13 bicis** de 029 (30/31) a 256 (2/22)
3. Llevar **7 bicis** de 117 (29/31) a 085 (2/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2176 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
