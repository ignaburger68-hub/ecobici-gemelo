# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 04:52 (hora de Ciudad de México).

## Último pronóstico: 07/12 22:56 a 23:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.0 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.99 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.98 | 0.00 | 0-0 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.96 | 25-32 |
| 031 Hamburgo - Insurgentes | 1 / 35 | 0.89 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 1 / 15 | 0.86 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 1 / 17 | 0.72 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 23 | 0.53 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (32/32) a 020 (1/18)
2. Llevar **15 bicis** de 098 (28/30) a 117 (0/29)
3. Llevar **14 bicis** de 255 (30/33) a 031 (1/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1513 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.215 | 0.094 |
| Persistencia | 0.216 | 0.079 |
| Persistencia 0/1 | 0.216 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
