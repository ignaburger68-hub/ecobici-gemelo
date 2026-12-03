# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 12:24 (hora de Ciudad de México).

## Último pronóstico: 03/12 12:24 a 13:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 1 / 1 | 1.00 | 1.00 | 0-1 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 9-12 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.98 | 13-18 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.98 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.97 | 10-17 |
| 048 Independencia - Azueta | 0 / 7 | 0.97 | 0.10 | 0-6 |
| 114 Lucerna-Abraham González | 16 / 18 | 0.00 | 0.80 | 15-18 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.79 | 9-13 |
| 029 Reforma - Bucareli | 25 / 28 | 0.00 | 0.70 | 22-28 |
| 008 Reforma - General Prim | 13 / 14 | 0.00 | 0.68 | 8-14 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (16/18) a 041 (0/30)
2. Llevar **8 bicis** de 026 (12/12) a 256 (3/21)
3. Llevar **8 bicis** de 029 (25/28) a 086 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1177 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.230 | 0.088 |
| Persistencia | 0.234 | 0.069 |
| Persistencia 0/1 | 0.234 | 0.069 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
