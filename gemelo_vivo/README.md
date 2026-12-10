# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 08:57 (hora de Ciudad de México).

## Último pronóstico: 10/12 08:57 a 09:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.99 | 13-15 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.96 | 15-19 |
| 115 Roma-Dinamarca | 23 / 25 | 0.00 | 0.96 | 22-25 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.95 | 0.00 | 0-6 |
| 116 Londres-Roma | 0 / 8 | 0.75 | 0.92 | 8-8 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.91 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 0 / 15 | 0.91 | 0.03 | 3-12 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.90 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.88 | 13-17 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.68 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 113 (14/15) a 041 (2/31)
2. Llevar **11 bicis** de 115 (23/25) a 085 (1/15)
3. Llevar **12 bicis** de 118 (18/19) a 260 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1666 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.209 | 0.083 |
| Persistencia 0/1 | 0.209 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
