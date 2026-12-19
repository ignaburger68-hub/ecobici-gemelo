# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 19:39 (hora de Ciudad de México).

## Último pronóstico: 18/12 19:39 a 20:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.7 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 22 | 1.00 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.99 | 25-30 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.98 | 16-20 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.97 | 25-31 |
| 114 Lucerna-Abraham González | 19 / 19 | 0.00 | 0.95 | 13-19 |
| 010 Reforma - Ramírez | 0 / 21 | 0.93 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 31 / 31 | 0.00 | 0.89 | 18-30 |
| 098 Emilio Dondé-Av. Balderas | 25 / 26 | 0.00 | 0.79 | 23-26 |
| 086 Sullivan-Insurgentes | 11 / 13 | 0.01 | 0.71 | 6-13 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (30/31) a 115 (0/22)
2. Llevar **11 bicis** de 270 (30/30) a 010 (0/21)
3. Llevar **9 bicis** de 260 (20/20) a 008 (4/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2269 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.097 |
| Persistencia 0/1 | 0.189 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
