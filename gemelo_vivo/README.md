# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 17:40 (hora de Ciudad de México).

## Último pronóstico: 16/12 17:40 a 18:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.99 | 14-21 |
| 031 Hamburgo - Insurgentes | 37 / 37 | 0.00 | 0.94 | 20-34 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.92 | 8-16 |
| 026 Reforma - Versalles | 1 / 15 | 0.85 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.80 | 9-17 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.80 | 25-33 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.78 | 21-28 |
| 010 Reforma - Ramírez | 2 / 26 | 0.77 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 11 / 12 | 0.09 | 0.76 | 1-10 |
| 115 Roma-Dinamarca | 4 / 22 | 0.73 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (13/16) a 115 (4/22)
2. Llevar **12 bicis** de 116 (21/21) a 010 (2/26)
3. Llevar **10 bicis** de 260 (13/21) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2117 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
