# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 18:00 (hora de Ciudad de México).

## Último pronóstico: 31/12 18:00 a 19:00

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
| 020 Reforma- Río Támesis | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.94 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.89 | 0.00 | 0-8 |
| 117 Londres-Nápoles | 1 / 31 | 0.88 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.87 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 22 | 0.83 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 12 | 0.77 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.76 | 0.00 | 1-9 |
| 029 Reforma - Bucareli | 2 / 32 | 0.74 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 2 / 25 | 0.68 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 107-108 (34/54) a 020 (0/20)
2. Llevar **10 bicis** de 003 (19/30) a 118 (1/19)
3. Llevar **9 bicis** de 107-108 (34/54) a 041 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3187 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
