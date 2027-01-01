# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 19:25 (hora de Ciudad de México).

## Último pronóstico: 31/12 19:25 a 20:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.85 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 12 | 0.80 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.80 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.71 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.56 | 0.00 | 0-4 |
| 116 Londres-Roma | 3 / 22 | 0.52 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.50 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 10 / 11 | 0.00 | 0.46 | 6-11 |
| 031 Hamburgo - Insurgentes | 3 / 35 | 0.37 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 107-108 (38/55) a 270 (1/31)
2. Llevar **6 bicis** de 008 (10/11) a 010 (0/25)
3. Llevar **10 bicis** de 107-108 (38/55) a 112 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3193 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.088 |
| Persistencia 0/1 | 0.162 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
