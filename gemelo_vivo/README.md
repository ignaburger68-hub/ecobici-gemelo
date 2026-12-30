# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 09:13 (hora de Ciudad de México).

## Último pronóstico: 30/12 09:13 a 10:13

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
| 260 Av. Juárez-Balderas | 0 / 21 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.87 | 12-15 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.76 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.62 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.60 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.56 | 9-14 |
| 119 Turín-Abraham González | 2 / 29 | 0.52 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 4 / 29 | 0.32 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 21 / 30 | 0.00 | 0.26 | 21-29 |
| 048 Independencia - Azueta | 3 / 11 | 0.16 | 0.07 | 2-9 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (14/15) a 260 (0/21)
2. Llevar **7 bicis** de 085 (12/14) a 086 (2/16)
3. Llevar **11 bicis** de 117 (21/30) a 119 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3079 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
