# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 11:58 (hora de Ciudad de México).

## Último pronóstico: 07/12 11:57 a 12:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.99 | 18-22 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.74 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.67 | 8-13 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.63 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.63 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.52 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.45 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 114 (22/22) a 270 (0/31)
2. Llevar **7 bicis** de 113 (11/13) a 256 (0/19)
3. Llevar **7 bicis** de 031 (27/31) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1463 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.217 | 0.095 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
