# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 08:16 (hora de Ciudad de México).

## Último pronóstico: 21/12 08:16 a 09:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 19 | 0.97 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.96 | 0.00 | 0-1 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.94 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.89 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.87 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.87 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 9 / 15 | 0.00 | 0.64 | 10-15 |
| 026 Reforma - Versalles | 11 / 15 | 0.00 | 0.53 | 9-15 |
| 048 Independencia - Azueta | 5 / 11 | 0.35 | 0.03 | 0-7 |
| 270 De la República-Ponciano Arr | 12 / 32 | 0.32 | 0.00 | 0-11 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (9/15) a 263 (2/29)
2. Llevar **8 bicis** de 026 (11/15) a 020 (0/19)
3. Llevar **13 bicis** de 117 (17/31) a 041 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2435 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
