# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 18:15 (hora de Ciudad de México).

## Último pronóstico: 10/12 18:15 a 19:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.95 | 17-20 |
| 086 Sullivan-Insurgentes | 11 / 11 | 0.18 | 0.93 | 1-10 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.93 | 30-33 |
| 555 Ribera de San Cosme - Insurg | 20 / 31 | 0.00 | 0.93 | 28-31 |
| 048 Independencia - Azueta | 6 / 8 | 0.03 | 0.88 | 4-8 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.86 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 21 | 0.86 | 0.00 | 0-9 |
| 114 Lucerna-Abraham González | 4 / 22 | 0.67 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 13 / 14 | 0.02 | 0.65 | 6-13 |
| 118 Liverpool-Dinamarca | 4 / 19 | 0.60 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (20/31) a 115 (2/21)
2. Llevar **15 bicis** de 029 (28/33) a 114 (4/22)
3. Llevar **10 bicis** de 260 (16/20) a 012 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1705 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.085 |
| Persistencia 0/1 | 0.206 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
