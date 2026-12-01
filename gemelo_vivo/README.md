# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 14:29 (hora de Ciudad de México).

## Último pronóstico: 01/12 14:29 a 15:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.97 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.97 | 7-15 |
| 048 Independencia - Azueta | 1 / 10 | 0.91 | 0.01 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.87 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.80 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.75 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 3 / 30 | 0.70 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.68 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (15/15) a 256 (1/21)
2. Llevar **12 bicis** de 029 (20/29) a 041 (0/31)
3. Llevar **6 bicis** de 114 (16/20) a 048 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1044 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
