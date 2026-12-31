# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 14:39 (hora de Ciudad de México).

## Último pronóstico: 31/12 14:39 a 15:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.98 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.98 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 1 / 21 | 0.89 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.87 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 2 / 13 | 0.76 | 0.00 | 0-5 |
| 116 Londres-Roma | 2 / 22 | 0.71 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.55 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 2 / 10 | 0.48 | 0.07 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 26 | 0.41 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (27/35) a 041 (0/27)
2. Llevar **9 bicis** de 119 (19/27) a 026 (0/13)
3. Llevar **13 bicis** de 107-108 (26/56) a 115 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3173 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
