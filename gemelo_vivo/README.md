# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 20:13 (hora de Ciudad de México).

## Último pronóstico: 01/12 20:13 a 21:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 18 | 1.00 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 13 | 1.00 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 14 | 1.00 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 116 Londres-Roma | 1 / 20 | 0.97 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.93 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 23 | 0.93 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 450 (26/27) a 114 (0/18)
2. Llevar **13 bicis** de 555 (27/30) a 116 (1/20)
3. Llevar **8 bicis** de 260 (14/16) a 115 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1068 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.081 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
