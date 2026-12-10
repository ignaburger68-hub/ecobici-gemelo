# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 20:37 (hora de Ciudad de México).

## Último pronóstico: 09/12 20:37 a 21:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 115 Roma-Dinamarca | 0 / 23 | 0.97 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.95 | 26-33 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.79 | 0.00 | 0-5 |
| 116 Londres-Roma | 1 / 21 | 0.78 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 16 | 0.76 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.71 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.60 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 7 / 10 | 0.01 | 0.51 | 5-10 |
| 003 Reforma - Insurgentes | 6 / 30 | 0.45 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (32/33) a 041 (3/28)
2. Llevar **15 bicis** de 029 (33/33) a 115 (0/23)
3. Llevar **11 bicis** de 255 (25/30) a 116 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1643 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
