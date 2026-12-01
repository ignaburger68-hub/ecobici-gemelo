# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 11:39 (hora de Ciudad de México).

## Último pronóstico: 01/12 11:39 a 12:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 020 Reforma- Río Támesis | 0 / 22 | 1.00 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.97 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 1 / 33 | 0.92 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.87 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.85 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.81 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (20/21) a 555 (1/33)
2. Llevar **8 bicis** de 118 (14/15) a 270 (0/30)
3. Llevar **11 bicis** de 117 (26/29) a 112 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1032 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
