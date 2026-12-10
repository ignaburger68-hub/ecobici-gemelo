# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 11:05 (hora de Ciudad de México).

## Último pronóstico: 10/12 11:05 a 12:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 14-19 |
| 116 Londres-Roma | 23 / 23 | 0.00 | 0.99 | 18-23 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.99 | 28-35 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 19-23 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.97 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.91 | 21-28 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.90 | 10-14 |
| 048 Independencia - Azueta | 1 / 10 | 0.87 | 0.01 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.77 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.74 | 25-30 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 116 (23/23) a 041 (0/31)
2. Llevar **8 bicis** de 031 (35/35) a 086 (1/13)
3. Llevar **6 bicis** de 118 (19/19) a 048 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1675 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.209 | 0.083 |
| Persistencia 0/1 | 0.209 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
