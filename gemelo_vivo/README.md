# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 20:35 (hora de Ciudad de México).

## Último pronóstico: 08/12 20:35 a 21:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 15-20 |
| 113 General Prim-Versalles | 0 / 13 | 0.97 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.91 | 24-29 |
| 555 Ribera de San Cosme - Insurg | 30 / 31 | 0.00 | 0.88 | 24-31 |
| 115 Roma-Dinamarca | 1 / 21 | 0.75 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.70 | 0.01 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.63 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 2 / 16 | 0.57 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (27/29) a 115 (1/21)
2. Llevar **11 bicis** de 555 (30/31) a 008 (0/14)
3. Llevar **8 bicis** de 450 (28/28) a 113 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1571 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
