# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 16:34 (hora de Ciudad de México).

## Último pronóstico: 31/12 16:34 a 17:34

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
| 117 Londres-Nápoles | 0 / 30 | 1.00 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 25 | 0.99 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 22 | 0.81 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 13 | 0.76 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 1 / 13 | 0.76 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.61 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 3 / 19 | 0.58 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (13/17) a 117 (0/30)
2. Llevar **7 bicis** de 260 (12/15) a 010 (0/25)
3. Llevar **13 bicis** de 098 (22/29) a 041 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3181 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
