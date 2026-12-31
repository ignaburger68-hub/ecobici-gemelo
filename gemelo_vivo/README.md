# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 17:31 (hora de Ciudad de México).

## Último pronóstico: 31/12 17:31 a 18:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 22 | 1.00 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 1.00 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 1 / 31 | 0.96 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 2 / 12 | 0.95 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.90 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.86 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 2 / 25 | 0.84 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.84 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.81 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.81 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (16/17) a 041 (0/26)
2. Llevar **15 bicis** de 107-108 (35/55) a 115 (0/22)
3. Llevar **10 bicis** de 107-108 (35/55) a 117 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3185 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
