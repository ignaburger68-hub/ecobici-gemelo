# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 20:52 (hora de Ciudad de México).

## Último pronóstico: 29/12 20:52 a 21:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.92 | 12-17 |
| 029 Reforma - Bucareli | 31 / 34 | 0.00 | 0.66 | 28-34 |
| 031 Hamburgo - Insurgentes | 34 / 36 | 0.00 | 0.44 | 27-35 |
| 010 Reforma - Ramírez | 4 / 27 | 0.41 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.23 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 18 / 23 | 0.00 | 0.14 | 14-22 |
| 003 Reforma - Insurgentes | 26 / 30 | 0.00 | 0.14 | 19-29 |
| 048 Independencia - Azueta | 6 / 11 | 0.04 | 0.11 | 3-9 |
| 026 Reforma - Versalles | 11 / 15 | 0.00 | 0.10 | 6-13 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.09 | 11-17 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (16/17) a 010 (4/27)
2. Llevar **12 bicis** de 029 (31/34) a 114 (3/23)
3. Llevar **8 bicis** de 031 (34/36) a 270 (7/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3057 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
