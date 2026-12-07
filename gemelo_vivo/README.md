# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 09:21 (hora de Ciudad de México).

## Último pronóstico: 07/12 09:21 a 10:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.92 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 33 | 0.88 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 24 / 30 | 0.00 | 0.76 | 26-30 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.72 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.72 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.70 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 15 / 23 | 0.00 | 0.56 | 16-23 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 113 (14/14) a 256 (1/21)
2. Llevar **14 bicis** de 118 (18/18) a 270 (1/33)
3. Llevar **10 bicis** de 117 (24/30) a 086 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1452 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
