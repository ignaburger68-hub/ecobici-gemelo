# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 10:56 (hora de Ciudad de México).

## Último pronóstico: 01/12 10:56 a 11:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 14 / 14 | 0.00 | 0.98 | 10-14 |
| 555 Ribera de San Cosme - Insurg | 0 / 33 | 0.98 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.00 | 0.98 | 12-16 |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.97 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.83 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.83 | 23-29 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.78 | 16-21 |
| 115 Roma-Dinamarca | 22 / 23 | 0.00 | 0.73 | 17-23 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (16/16) a 555 (0/33)
2. Llevar **15 bicis** de 117 (28/29) a 255 (0/33)
3. Llevar **8 bicis** de 114 (20/21) a 085 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1029 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.060 |
| Persistencia 0/1 | 0.237 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
