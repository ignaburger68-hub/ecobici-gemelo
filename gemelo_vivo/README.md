# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 16:07 (hora de Ciudad de México).

## Último pronóstico: 10/12 16:07 a 17:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 23 | 1.00 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.98 | 0.00 | 0-5 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.94 | 12-20 |
| 115 Roma-Dinamarca | 1 / 21 | 0.92 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.91 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 2 / 13 | 0.73 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 33 / 34 | 0.00 | 0.69 | 25-34 |
| 086 Sullivan-Insurgentes | 8 / 12 | 0.02 | 0.65 | 6-12 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.64 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.56 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (20/20) a 010 (0/23)
2. Llevar **12 bicis** de 031 (33/34) a 115 (1/21)
3. Llevar **5 bicis** de 086 (8/12) a 026 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1696 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.085 |
| Persistencia 0/1 | 0.207 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
