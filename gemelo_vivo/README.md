# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 06:22 (hora de Ciudad de México).

## Último pronóstico: 21/12 06:22 a 07:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 25 | 1.00 | 0.00 | 0-1 |
| 086 Sullivan-Insurgentes | 1 / 11 | 0.89 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.87 | 15-17 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.79 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.64 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 1 / 11 | 0.63 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.44 | 10-17 |
| 012 Río Lerma - Villalongín | 8 / 11 | 0.00 | 0.28 | 6-11 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.27 | 0.00 | 1-6 |
| 008 Reforma - General Prim | 2 / 12 | 0.21 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 118 (16/17) a 086 (1/11)
2. Llevar **6 bicis** de 260 (17/18) a 263 (0/25)
3. Llevar **5 bicis** de 012 (8/11) a 041 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2429 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
