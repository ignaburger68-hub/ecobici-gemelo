# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 10:04 (hora de Ciudad de México).

## Último pronóstico: 07/12 10:04 a 11:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 1.00 | 15-18 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 255 José Rosas Moreno-Guillermo  | 0 / 31 | 0.99 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.98 | 14-17 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.98 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.96 | 20-22 |
| 555 Ribera de San Cosme - Insurg | 0 / 31 | 0.94 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.76 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.68 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (30/30) a 255 (0/31)
2. Llevar **13 bicis** de 113 (14/14) a 256 (0/20)
3. Llevar **15 bicis** de 118 (18/18) a 555 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1455 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
