# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 18:30 (hora de Ciudad de México).

## Último pronóstico: 29/12 18:30 a 19:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.99 | 6-10 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.99 | 27-32 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.85 | 15-22 |
| 086 Sullivan-Insurgentes | 13 / 14 | 0.01 | 0.83 | 6-14 |
| 115 Roma-Dinamarca | 1 / 24 | 0.82 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.76 | 27-33 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.65 | 14-20 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.59 | 12-19 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.53 | 0.00 | 1-9 |
| 003 Reforma - Insurgentes | 24 / 28 | 0.00 | 0.53 | 21-28 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (32/32) a 115 (1/24)
2. Llevar **7 bicis** de 048 (10/10) a 119 (3/25)
3. Llevar **17 bicis** de 029 (28/33) a 255 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3047 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
