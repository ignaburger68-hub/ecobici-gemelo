# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 08:43 (hora de Ciudad de México).

## Último pronóstico: 31/12 08:43 a 09:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 2 / 34 | 0.75 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 26 | 0.45 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 5 / 16 | 0.28 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.25 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.16 | 0.00 | 0-7 |
| 116 Londres-Roma | 4 / 21 | 0.14 | 0.00 | 1-8 |
| 260 Av. Juárez-Balderas | 4 / 20 | 0.14 | 0.00 | 1-7 |
| 008 Reforma - General Prim | 10 / 14 | 0.00 | 0.11 | 7-13 |
| 003 Reforma - Insurgentes | 23 / 26 | 0.00 | 0.10 | 18-25 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 003 (23/26) a 555 (2/34)
2. Llevar **5 bicis** de 115 (14/24) a 048 (0/11)
3. Llevar **5 bicis** de 008 (10/14) a 041 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3148 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.090 |
| Persistencia 0/1 | 0.162 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
