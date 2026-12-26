# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 18:30 (hora de Ciudad de México).

## Último pronóstico: 25/12 18:30 a 19:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.68 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 26 / 31 | 0.00 | 0.45 | 25-31 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.43 | 0.00 | 0-6 |
| 107-108 Tolsa-Balderas | 2 / 54 | 0.38 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 3 / 14 | 0.37 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.25 | 0.00 | 3-13 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.00 | 0.17 | 6-11 |
| 008 Reforma - General Prim | 4 / 16 | 0.15 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 4 / 17 | 0.12 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 270 (26/31) a 026 (0/14)
2. Llevar **11 bicis** de 450 (16/29) a 114 (2/23)
3. Llevar **4 bicis** de 085 (9/12) a 020 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2762 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.092 |
| Persistencia 0/1 | 0.172 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
