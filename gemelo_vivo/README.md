# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 19:11 (hora de Ciudad de México).

## Último pronóstico: 09/12 19:11 a 20:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 012 Río Lerma - Villalongín | 0 / 9 | 0.99 | 0.01 | 0-5 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.98 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 1 / 27 | 0.94 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.90 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 25 / 32 | 0.00 | 0.84 | 27-32 |
| 115 Roma-Dinamarca | 2 / 16 | 0.82 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 1 / 24 | 0.61 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 5 / 7 | 0.43 | 0.56 | 0-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (25/32) a 117 (1/27)
2. Llevar **12 bicis** de 260 (19/19) a 008 (0/14)
3. Llevar **11 bicis** de 029 (22/33) a 020 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1637 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
