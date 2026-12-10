# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 19:25 (hora de Ciudad de México).

## Último pronóstico: 09/12 19:25 a 20:25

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
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 555 Ribera de San Cosme - Insurg | 29 / 32 | 0.00 | 0.94 | 27-32 |
| 117 Londres-Nápoles | 2 / 29 | 0.81 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 27 | 0.79 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 3 / 19 | 0.77 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 6 / 8 | 0.07 | 0.68 | 3-8 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.64 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 4 / 16 | 0.46 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.43 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 27 / 34 | 0.00 | 0.43 | 23-33 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (29/32) a 003 (2/27)
2. Llevar **15 bicis** de 260 (20/20) a 117 (2/29)
3. Llevar **11 bicis** de 029 (27/34) a 115 (3/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1638 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
