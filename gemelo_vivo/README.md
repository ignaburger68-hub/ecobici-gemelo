# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 17:17 (hora de Ciudad de México).

## Último pronóstico: 31/12 17:17 a 18:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 12 | 1.00 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 22 | 0.98 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 1 / 13 | 0.89 | 0.00 | 0-2 |
| 031 Hamburgo - Insurgentes | 1 / 34 | 0.87 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 25 | 0.75 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 1 / 32 | 0.75 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (14/17) a 117 (0/31)
2. Llevar **10 bicis** de 555 (21/34) a 026 (0/12)
3. Llevar **18 bicis** de 107-108 (33/55) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3184 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
