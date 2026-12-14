# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 16:52 (hora de Ciudad de México).

## Último pronóstico: 14/12 16:52 a 17:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 19-20 |
| 555 Ribera de San Cosme - Insurg | 31 / 33 | 0.00 | 0.97 | 29-33 |
| 008 Reforma - General Prim | 0 / 17 | 0.95 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 10 / 14 | 0.00 | 0.92 | 10-14 |
| 029 Reforma - Bucareli | 29 / 32 | 0.00 | 0.89 | 29-32 |
| 048 Independencia - Azueta | 5 / 7 | 0.06 | 0.86 | 4-7 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.00 | 0.83 | 12-17 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.76 | 0.00 | 2-13 |
| 098 Emilio Dondé-Av. Balderas | 27 / 29 | 0.00 | 0.71 | 25-29 |
| 115 Roma-Dinamarca | 3 / 22 | 0.69 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (20/20) a 115 (3/22)
2. Llevar **18 bicis** de 555 (31/33) a 270 (1/32)
3. Llevar **12 bicis** de 029 (29/32) a 010 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1972 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
