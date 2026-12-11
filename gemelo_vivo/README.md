# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 12:50 (hora de Ciudad de México).

## Último pronóstico: 11/12 12:50 a 13:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 8 | 0.98 | 0.02 | 0-4 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 086 Sullivan-Insurgentes | 0 / 12 | 0.97 | 0.01 | 0-6 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.97 | 12-19 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.94 | 10-19 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.92 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.92 | 16-21 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.85 | 11-15 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.83 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.79 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (20/21) a 041 (1/30)
2. Llevar **10 bicis** de 113 (13/15) a 260 (2/20)
3. Llevar **7 bicis** de 116 (19/19) a 086 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1753 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.205 | 0.096 |
| Persistencia | 0.203 | 0.088 |
| Persistencia 0/1 | 0.203 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
