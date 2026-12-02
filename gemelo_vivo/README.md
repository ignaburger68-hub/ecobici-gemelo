# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 18:19 (hora de Ciudad de México).

## Último pronóstico: 01/12 18:19 a 19:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 12 | 1.00 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 0 / 13 | 1.00 | 0.01 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 14 | 1.00 | 0.00 | 0-1 |
| 008 Reforma - General Prim | 1 / 12 | 1.00 | 0.00 | 0-1 |
| 031 Hamburgo - Insurgentes | 2 / 26 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 28 | 0.99 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 115 Roma-Dinamarca | 1 / 23 | 0.98 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 029 (30/30) a 031 (2/26)
2. Llevar **10 bicis** de 260 (13/17) a 008 (1/12)
3. Llevar **15 bicis** de 107-108 (20/55) a 117 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1060 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.081 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
