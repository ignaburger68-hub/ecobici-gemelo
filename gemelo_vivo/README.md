# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 21:16 (hora de Ciudad de México).

## Último pronóstico: 16/12 21:16 a 22:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.99 | 26-29 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.99 | 29-31 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 23 | 0.88 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 2 / 29 | 0.81 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.74 | 27-34 |
| 026 Reforma - Versalles | 2 / 15 | 0.70 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.69 | 24-32 |
| 255 José Rosas Moreno-Guillermo  | 33 / 35 | 0.00 | 0.65 | 31-35 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (21/21) a 115 (2/23)
2. Llevar **19 bicis** de 098 (31/31) a 117 (2/29)
3. Llevar **12 bicis** de 029 (33/34) a 112 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2132 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.050 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.196 | 0.095 |
| Persistencia 0/1 | 0.196 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
