# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 09:40 (hora de Ciudad de México).

## Último pronóstico: 10/12 09:40 a 10:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 1.00 | 20-23 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 17-19 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.99 | 28-30 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 24 / 25 | 0.00 | 0.93 | 22-25 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.91 | 11-14 |
| 119 Turín-Abraham González | 0 / 15 | 0.90 | 0.03 | 3-12 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.90 | 12-15 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (29/30) a 041 (0/31)
2. Llevar **15 bicis** de 114 (23/23) a 256 (1/20)
3. Llevar **13 bicis** de 118 (19/19) a 260 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1669 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
