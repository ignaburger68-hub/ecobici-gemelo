# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 12:00 (hora de Ciudad de México).

## Último pronóstico: 09/12 12:00 a 13:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 0 / 26 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 9 | 0.81 | 0.04 | 0-6 |
| 116 Londres-Roma | 14 / 17 | 0.00 | 0.78 | 11-17 |
| 119 Turín-Abraham González | 1 / 17 | 0.77 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 9 / 11 | 0.00 | 0.66 | 6-11 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.01 | 0.52 | 6-15 |
| 048 Independencia - Azueta | 5 / 7 | 0.19 | 0.44 | 1-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 256 (0/20)
2. Llevar **10 bicis** de 116 (14/17) a 263 (0/27)
3. Llevar **6 bicis** de 026 (9/11) a 119 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1607 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
