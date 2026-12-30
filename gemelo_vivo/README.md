# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 13:01 (hora de Ciudad de México).

## Último pronóstico: 30/12 13:00 a 14:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.97 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.96 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.90 | 12-15 |
| 119 Turín-Abraham González | 1 / 28 | 0.72 | 0.00 | 1-9 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.49 | 9-15 |
| 085 Rosas Moreno - Sullivan | 12 / 15 | 0.00 | 0.44 | 8-15 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.42 | 12-19 |
| 117 Londres-Nápoles | 28 / 31 | 0.00 | 0.29 | 24-31 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.22 | 0.00 | 1-10 |
| 031 Hamburgo - Insurgentes | 29 / 37 | 0.00 | 0.22 | 26-36 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (14/15) a 086 (0/17)
2. Llevar **8 bicis** de 118 (15/19) a 119 (1/28)
3. Llevar **6 bicis** de 012 (12/15) a 256 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3095 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.165 | 0.089 |
| Persistencia 0/1 | 0.165 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
