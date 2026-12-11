# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 11:53 (hora de Ciudad de México).

## Último pronóstico: 11/12 11:53 a 12:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 16-21 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 11-18 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.99 | 17-22 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.98 | 7-12 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.86 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 8 | 0.84 | 0.03 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.54 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 13 / 15 | 0.00 | 0.37 | 8-14 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.35 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 116 (22/22) a 086 (0/13)
2. Llevar **13 bicis** de 114 (21/21) a 041 (1/31)
3. Llevar **5 bicis** de 118 (19/19) a 048 (1/8)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1749 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
