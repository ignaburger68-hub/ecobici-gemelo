# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 09:54 (hora de Ciudad de México).

## Último pronóstico: 31/12 09:54 a 10:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.98 | 10-14 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.74 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 1 / 11 | 0.66 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.61 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 2 / 19 | 0.60 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 26 | 0.43 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 5 / 34 | 0.33 | 0.00 | 0-8 |
| 256 Gómez Farías-Sadi Carnot | 4 / 22 | 0.16 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.16 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 6 / 10 | 0.04 | 0.14 | 3-9 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (14/14) a 112 (1/23)
2. Llevar **9 bicis** de 115 (18/24) a 260 (2/19)
3. Llevar **4 bicis** de 003 (21/26) a 048 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3153 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
