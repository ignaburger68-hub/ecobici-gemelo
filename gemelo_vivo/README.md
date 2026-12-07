# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 10:32 (hora de Ciudad de México).

## Último pronóstico: 07/12 10:32 a 11:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 255 José Rosas Moreno-Guillermo  | 0 / 30 | 0.99 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 0.98 | 26-29 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.97 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 31 / 32 | 0.00 | 0.97 | 29-32 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.95 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.93 | 19-22 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.85 | 10-13 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.77 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.68 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 031 (31/32) a 255 (0/30)
2. Llevar **11 bicis** de 117 (29/29) a 256 (0/20)
3. Llevar **8 bicis** de 114 (21/22) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1457 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
