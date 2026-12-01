# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 15:12 (hora de Ciudad de México).

## Último pronóstico: 01/12 15:12 a 16:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.98 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.95 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.92 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.88 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.72 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 24 / 26 | 0.00 | 0.68 | 15-25 |
| 260 Av. Juárez-Balderas | 4 / 17 | 0.67 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 2 / 10 | 0.66 | 0.02 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 119 (24/26) a 010 (0/25)
2. Llevar **8 bicis** de 116 (15/20) a 085 (1/14)
3. Llevar **10 bicis** de 031 (20/29) a 041 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1047 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.060 |
| Persistencia 0/1 | 0.238 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
