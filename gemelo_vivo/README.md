# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 09:50 (hora de Ciudad de México).

## Último pronóstico: 07/12 09:50 a 10:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 1.00 | 15-18 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.98 | 12-14 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.97 | 13-17 |
| 114 Lucerna-Abraham González | 20 / 22 | 0.00 | 0.93 | 20-22 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.92 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.80 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.68 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 3 / 21 | 0.51 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (30/30) a 086 (1/17)
2. Llevar **11 bicis** de 113 (13/14) a 255 (1/32)
3. Llevar **14 bicis** de 118 (18/18) a 555 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1454 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
