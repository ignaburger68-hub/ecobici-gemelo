# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 17:03 (hora de Ciudad de México).

## Último pronóstico: 31/12 17:03 a 18:03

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
| 117 Londres-Nápoles | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.91 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 2 / 12 | 0.90 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.86 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 2 / 32 | 0.76 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 107-108 (30/55) a 117 (0/31)
2. Llevar **13 bicis** de 555 (23/34) a 010 (0/25)
3. Llevar **11 bicis** de 450 (17/28) a 115 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3183 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
