# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 22:19 (hora de Ciudad de México).

## Último pronóstico: 30/12 22:19 a 23:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.98 | 12-17 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.97 | 12-15 |
| 010 Reforma - Ramírez | 1 / 26 | 0.81 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 21 / 22 | 0.00 | 0.68 | 18-22 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.58 | 16-21 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.56 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 26 / 27 | 0.00 | 0.46 | 24-27 |
| 029 Reforma - Bucareli | 30 / 32 | 0.00 | 0.43 | 28-32 |
| 020 Reforma- Río Támesis | 21 / 22 | 0.00 | 0.41 | 17-22 |
| 031 Hamburgo - Insurgentes | 5 / 36 | 0.28 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (17/17) a 010 (1/26)
2. Llevar **11 bicis** de 256 (21/22) a 041 (2/27)
3. Llevar **8 bicis** de 012 (15/15) a 031 (5/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3134 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
