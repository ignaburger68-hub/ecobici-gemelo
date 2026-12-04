# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 10:03 (hora de Ciudad de México).

## Último pronóstico: 04/12 10:03 a 11:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 1.00 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.97 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.84 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.83 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 9 | 0.03 | 0.82 | 3-9 |
| 116 Londres-Roma | 16 / 18 | 0.00 | 0.75 | 13-18 |
| 026 Reforma - Versalles | 10 / 12 | 0.00 | 0.75 | 8-12 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.72 | 19-24 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (11/11) a 041 (0/29)
2. Llevar **9 bicis** de 114 (17/17) a 086 (2/15)
3. Llevar **8 bicis** de 117 (21/26) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1239 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.221 | 0.092 |
| Persistencia | 0.224 | 0.076 |
| Persistencia 0/1 | 0.224 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
