# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 17:00 (hora de Ciudad de México).

## Último pronóstico: 08/12 17:00 a 18:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 14-20 |
| 086 Sullivan-Insurgentes | 12 / 12 | 0.03 | 0.98 | 4-12 |
| 113 General Prim-Versalles | 13 / 13 | 0.06 | 0.97 | 3-12 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.93 | 13-23 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.92 | 0.00 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.84 | 0.00 | 1-10 |
| 115 Roma-Dinamarca | 22 / 22 | 0.05 | 0.84 | 4-18 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.82 | 0.00 | 1-11 |
| 026 Reforma - Versalles | 3 / 12 | 0.77 | 0.01 | 0-6 |
| 112 Av. Morelos-Abraham González | 3 / 21 | 0.73 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (12/12) a 041 (2/31)
2. Llevar **11 bicis** de 116 (20/20) a 010 (10/24)
3. Llevar **6 bicis** de 113 (13/13) a 026 (3/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1556 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
