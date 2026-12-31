# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 11:49 (hora de Ciudad de México).

## Último pronóstico: 31/12 11:49 a 12:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 1.00 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 23 | 0.93 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 1 / 13 | 0.88 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 4 / 26 | 0.57 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 6 / 14 | 0.37 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 4 / 14 | 0.36 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 33 / 35 | 0.00 | 0.35 | 25-34 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (33/35) a 041 (0/27)
2. Llevar **12 bicis** de 107-108 (31/55) a 086 (0/17)
3. Llevar **12 bicis** de 003 (21/29) a 115 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3161 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
