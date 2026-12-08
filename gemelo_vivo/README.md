# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 06:45 (hora de Ciudad de México).

## Último pronóstico: 08/12 06:45 a 07:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.96 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 0 / 28 | 0.94 | 0.00 | 1-10 |
| 114 Lucerna-Abraham González | 1 / 18 | 0.85 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 1 / 14 | 0.58 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 15 | 0.54 | 0.00 | 1-7 |
| 115 Roma-Dinamarca | 1 / 23 | 0.50 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 7 / 16 | 0.50 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 3 / 18 | 0.29 | 0.00 | 1-9 |
| 026 Reforma - Versalles | 2 / 13 | 0.27 | 0.01 | 0-6 |
| 116 Londres-Roma | 3 / 22 | 0.25 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 098 (28/30) a 041 (0/30)
2. Llevar **10 bicis** de 119 (21/26) a 114 (1/18)
3. Llevar **6 bicis** de 259 (21/27) a 086 (7/16)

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
