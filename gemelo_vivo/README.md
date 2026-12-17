# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 09:07 (hora de Ciudad de México).

## Último pronóstico: 17/12 09:06 a 10:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.98 | 15-19 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.95 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 19 / 23 | 0.00 | 0.93 | 20-23 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.90 | 13-17 |
| 113 General Prim-Versalles | 11 / 14 | 0.00 | 0.89 | 11-14 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.73 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 19 / 30 | 0.00 | 0.70 | 24-30 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.66 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.50 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.44 | 0.02 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (19/23) a 086 (1/16)
2. Llevar **17 bicis** de 117 (19/30) a 041 (4/30)
3. Llevar **10 bicis** de 113 (11/14) a 256 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2153 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.198 | 0.104 |
| Persistencia | 0.195 | 0.095 |
| Persistencia 0/1 | 0.195 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
