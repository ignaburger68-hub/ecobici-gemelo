# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 10:08 (hora de Ciudad de México).

## Último pronóstico: 10/12 10:08 a 11:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 15-19 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 10-14 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.99 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 18-23 |
| 115 Roma-Dinamarca | 25 / 25 | 0.00 | 0.98 | 20-25 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.87 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (30/30) a 256 (0/20)
2. Llevar **10 bicis** de 113 (14/14) a 085 (0/15)
3. Llevar **15 bicis** de 114 (23/23) a 041 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1671 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
