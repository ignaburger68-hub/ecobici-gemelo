# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 13:42 (hora de Ciudad de México).

## Último pronóstico: 31/12 13:42 a 14:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.94 | 0.00 | 0-3 |
| 116 Londres-Roma | 2 / 22 | 0.90 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 1 / 13 | 0.85 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 22 | 0.85 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 25 | 0.74 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.65 | 0.01 | 0-6 |
| 114 Lucerna-Abraham González | 3 / 22 | 0.53 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.51 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 3 / 13 | 0.48 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 031 (22/35) a 041 (1/27)
2. Llevar **11 bicis** de 255 (21/34) a 116 (2/22)
3. Llevar **10 bicis** de 119 (17/27) a 115 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3169 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
