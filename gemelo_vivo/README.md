# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 17:26 (hora de Ciudad de México).

## Último pronóstico: 16/12 17:26 a 18:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 12-16 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.98 | 13-21 |
| 026 Reforma - Versalles | 0 / 15 | 0.97 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.12 | 0.94 | 1-11 |
| 048 Independencia - Azueta | 0 / 10 | 0.92 | 0.13 | 1-9 |
| 113 General Prim-Versalles | 11 / 12 | 0.03 | 0.87 | 4-12 |
| 010 Reforma - Ramírez | 2 / 26 | 0.86 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 36 / 37 | 0.00 | 0.86 | 24-35 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.85 | 0.00 | 1-11 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.84 | 26-33 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 086 (16/16) a 010 (2/26)
2. Llevar **10 bicis** de 029 (28/33) a 026 (0/15)
3. Llevar **11 bicis** de 116 (21/21) a 115 (4/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2116 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
