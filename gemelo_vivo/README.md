# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 20:21 (hora de Ciudad de México).

## Último pronóstico: 08/12 20:21 a 21:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 15-20 |
| 113 General Prim-Versalles | 0 / 13 | 0.98 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 14 | 0.98 | 0.00 | 0-3 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.98 | 13-19 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.97 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 28 / 29 | 0.00 | 0.92 | 25-29 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.92 | 25-28 |
| 117 Londres-Nápoles | 1 / 29 | 0.86 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 16 | 0.73 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.69 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 270 (28/29) a 117 (1/29)
2. Llevar **12 bicis** de 260 (20/20) a 112 (0/21)
3. Llevar **9 bicis** de 116 (19/19) a 113 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1570 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
