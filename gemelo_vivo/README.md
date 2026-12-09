# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 10:33 (hora de Ciudad de México).

## Último pronóstico: 09/12 10:33 a 11:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 026 Reforma - Versalles | 11 / 11 | 0.01 | 0.99 | 5-11 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.98 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 10 | 0.96 | 0.03 | 0-6 |
| 117 Londres-Nápoles | 27 / 29 | 0.00 | 0.84 | 25-29 |
| 260 Av. Juárez-Balderas | 1 / 19 | 0.83 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.82 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 18 | 0.64 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 10 / 13 | 0.00 | 0.63 | 8-13 |
| 098 Emilio Dondé-Av. Balderas | 1 / 26 | 0.58 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 118 (17/17) a 260 (1/19)
2. Llevar **12 bicis** de 117 (27/29) a 256 (1/20)
3. Llevar **5 bicis** de 026 (11/11) a 086 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1601 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
