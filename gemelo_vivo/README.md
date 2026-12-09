# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 20:49 (hora de Ciudad de México).

## Último pronóstico: 08/12 20:49 a 21:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.96 | 14-19 |
| 270 De la República-Ponciano Arr | 28 / 29 | 0.00 | 0.94 | 23-29 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.94 | 25-31 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.86 | 25-28 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.84 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 21 | 0.84 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 12 | 0.78 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.76 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (28/29) a 115 (1/21)
2. Llevar **12 bicis** de 555 (31/31) a 256 (1/19)
3. Llevar **11 bicis** de 260 (19/19) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1572 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
