# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 20:08 (hora de Ciudad de México).

## Último pronóstico: 09/12 20:08 a 21:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 27-33 |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.95 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.92 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 10 / 12 | 0.01 | 0.91 | 7-12 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.81 | 28-34 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.72 | 7-11 |
| 116 Londres-Roma | 1 / 21 | 0.71 | 0.01 | 1-12 |
| 256 Gómez Farías-Sadi Carnot | 19 / 22 | 0.00 | 0.59 | 14-22 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.44 | 0.01 | 1-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 003 (1/30)
2. Llevar **8 bicis** de 086 (10/12) a 020 (0/19)
3. Llevar **12 bicis** de 029 (33/34) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1641 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
