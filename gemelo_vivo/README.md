# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 21:07 (hora de Ciudad de México).

## Último pronóstico: 29/12 21:06 a 22:06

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
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.90 | 12-17 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.63 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.51 | 27-33 |
| 031 Hamburgo - Insurgentes | 35 / 37 | 0.00 | 0.47 | 29-37 |
| 010 Reforma - Ramírez | 5 / 27 | 0.33 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 5 / 32 | 0.31 | 0.00 | 1-9 |
| 048 Independencia - Azueta | 6 / 11 | 0.01 | 0.25 | 4-11 |
| 260 Av. Juárez-Balderas | 6 / 19 | 0.01 | 0.15 | 7-18 |
| 003 Reforma - Insurgentes | 26 / 31 | 0.00 | 0.14 | 20-29 |
| 118 Liverpool-Dinamarca | 14 / 18 | 0.00 | 0.10 | 10-17 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (16/17) a 114 (1/23)
2. Llevar **13 bicis** de 029 (29/33) a 010 (5/27)
3. Llevar **12 bicis** de 031 (35/37) a 270 (5/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3058 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
