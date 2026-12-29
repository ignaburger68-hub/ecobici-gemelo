# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 15:23 (hora de Ciudad de México).

## Último pronóstico: 29/12 15:23 a 16:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 27 | 0.98 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 36 / 36 | 0.00 | 0.96 | 29-36 |
| 048 Independencia - Azueta | 1 / 10 | 0.90 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 13 | 0.87 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.80 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.70 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.66 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.65 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (36/36) a 010 (0/27)
2. Llevar **14 bicis** de 117 (28/31) a 255 (0/33)
3. Llevar **8 bicis** de 029 (26/33) a 026 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3034 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
