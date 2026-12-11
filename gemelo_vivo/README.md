# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 11:24 (hora de Ciudad de México).

## Último pronóstico: 11/12 11:24 a 12:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.96 | 0.00 | 0-8 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.94 | 14-21 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.92 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 7 | 0.89 | 0.03 | 0-4 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.86 | 10-15 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.72 | 11-19 |
| 026 Reforma - Versalles | 11 / 12 | 0.01 | 0.68 | 5-12 |
| 115 Roma-Dinamarca | 24 / 26 | 0.00 | 0.51 | 16-25 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (21/21) a 041 (0/31)
2. Llevar **8 bicis** de 116 (21/21) a 086 (1/13)
3. Llevar **8 bicis** de 113 (14/15) a 260 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1747 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.205 | 0.096 |
| Persistencia | 0.204 | 0.088 |
| Persistencia 0/1 | 0.204 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
