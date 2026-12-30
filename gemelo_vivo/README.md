# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 08:30 (hora de Ciudad de México).

## Último pronóstico: 30/12 08:30 a 09:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.77 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.69 | 8-14 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.54 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 3 / 29 | 0.49 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.49 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 4 / 22 | 0.45 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.45 | 0.00 | 1-10 |
| 113 General Prim-Versalles | 9 / 15 | 0.00 | 0.30 | 8-15 |
| 085 Rosas Moreno - Sullivan | 10 / 13 | 0.01 | 0.27 | 6-13 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 026 (12/14) a 048 (0/10)
2. Llevar **6 bicis** de 113 (9/15) a 020 (1/21)
3. Llevar **6 bicis** de 115 (12/24) a 086 (4/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3076 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.165 | 0.090 |
| Persistencia 0/1 | 0.165 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
