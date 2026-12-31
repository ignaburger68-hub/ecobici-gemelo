# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 07:04 (hora de Ciudad de México).

## Último pronóstico: 31/12 07:03 a 08:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.5 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.66 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 10 / 11 | 0.00 | 0.65 | 6-11 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.49 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.31 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 5 / 31 | 0.26 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 19 / 21 | 0.00 | 0.23 | 12-20 |
| 116 Londres-Roma | 3 / 21 | 0.21 | 0.00 | 1-6 |
| 010 Reforma - Ramírez | 5 / 26 | 0.13 | 0.00 | 1-9 |
| 003 Reforma - Insurgentes | 23 / 27 | 0.00 | 0.09 | 20-26 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 085 (10/11) a 114 (0/23)
2. Llevar **7 bicis** de 256 (19/21) a 086 (4/17)
3. Llevar **9 bicis** de 003 (23/27) a 112 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3141 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
