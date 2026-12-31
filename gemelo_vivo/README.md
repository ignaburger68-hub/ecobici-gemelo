# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 09:11 (hora de Ciudad de México).

## Último pronóstico: 31/12 09:11 a 10:11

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
| 260 Av. Juárez-Balderas | 1 / 17 | 0.74 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 11 | 0.60 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.57 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 8 / 10 | 0.00 | 0.45 | 5-10 |
| 555 Ribera de San Cosme - Insurg | 5 / 34 | 0.33 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.26 | 0.00 | 1-8 |
| 031 Hamburgo - Insurgentes | 3 / 36 | 0.23 | 0.00 | 1-9 |
| 112 Av. Morelos-Abraham González | 5 / 23 | 0.17 | 0.00 | 1-8 |
| 008 Reforma - General Prim | 10 / 14 | 0.00 | 0.14 | 7-13 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.11 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 085 (8/10) a 260 (1/17)
2. Llevar **7 bicis** de 115 (18/24) a 086 (3/17)
3. Llevar **4 bicis** de 008 (10/14) a 048 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3150 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
