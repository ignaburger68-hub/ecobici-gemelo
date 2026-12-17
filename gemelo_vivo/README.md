# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 20:33 (hora de Ciudad de México).

## Último pronóstico: 16/12 20:33 a 21:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 20 | 0.99 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 008 Reforma - General Prim | 0 / 15 | 0.98 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.97 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.94 | 25-31 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.82 | 26-30 |
| 117 Londres-Nápoles | 3 / 30 | 0.77 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 29 / 34 | 0.00 | 0.72 | 27-34 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.67 | 18-28 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.65 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (21/21) a 115 (0/20)
2. Llevar **20 bicis** de 029 (30/31) a 117 (3/30)
3. Llevar **15 bicis** de 555 (29/34) a 112 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2129 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.196 | 0.094 |
| Persistencia 0/1 | 0.196 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
