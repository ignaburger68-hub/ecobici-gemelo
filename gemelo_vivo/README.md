# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 21:21 (hora de Ciudad de México).

## Último pronóstico: 29/12 21:21 a 22:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 36 / 37 | 0.00 | 0.83 | 31-37 |
| 086 Sullivan-Insurgentes | 14 / 17 | 0.00 | 0.68 | 12-17 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.60 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 14 / 21 | 0.00 | 0.46 | 14-21 |
| 029 Reforma - Bucareli | 27 / 33 | 0.00 | 0.45 | 27-33 |
| 048 Independencia - Azueta | 7 / 11 | 0.01 | 0.33 | 5-11 |
| 270 De la República-Ponciano Arr | 4 / 32 | 0.26 | 0.00 | 1-9 |
| 010 Reforma - Ramírez | 4 / 26 | 0.22 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 23 / 30 | 0.00 | 0.11 | 20-28 |
| 112 Av. Morelos-Abraham González | 17 / 23 | 0.00 | 0.11 | 14-22 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (14/17) a 114 (1/23)
2. Llevar **13 bicis** de 031 (36/37) a 270 (4/32)
3. Llevar **13 bicis** de 029 (27/33) a 010 (4/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3059 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
