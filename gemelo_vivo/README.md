# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 09:49 (hora de Ciudad de México).

## Último pronóstico: 04/12 09:49 a 10:49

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
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.99 | 4-9 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.97 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 10 / 11 | 0.00 | 0.94 | 8-11 |
| 116 Londres-Roma | 17 / 18 | 0.00 | 0.81 | 13-18 |
| 086 Sullivan-Insurgentes | 3 / 13 | 0.79 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.78 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.76 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 22 / 24 | 0.00 | 0.67 | 19-24 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (17/17) a 041 (0/29)
2. Llevar **7 bicis** de 113 (10/11) a 086 (3/13)
3. Llevar **6 bicis** de 048 (9/9) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1238 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
