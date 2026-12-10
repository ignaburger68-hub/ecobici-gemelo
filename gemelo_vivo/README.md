# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 16:50 (hora de Ciudad de México).

## Último pronóstico: 10/12 16:49 a 17:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 14 km/h · día hábil

El clima multiplica los **retiros por 0.73** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 11 / 11 | 0.02 | 0.99 | 6-11 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.98 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.90 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 4 / 20 | 0.80 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.74 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 12 | 0.73 | 0.01 | 0-5 |
| 029 Reforma - Bucareli | 31 / 34 | 0.00 | 0.68 | 28-34 |
| 256 Gómez Farías-Sadi Carnot | 3 / 19 | 0.56 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.53 | 0.03 | 3-15 |
| 010 Reforma - Ramírez | 6 / 21 | 0.53 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (11/11) a 085 (1/15)
2. Llevar **12 bicis** de 029 (31/34) a 115 (4/20)
3. Llevar **7 bicis** de 003 (23/28) a 012 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1699 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
