# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 02:14 (hora de Ciudad de México).

## Último pronóstico: 04/12 22:56 a 23:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-0 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 27-30 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.92 | 0.00 | 0-1 |
| 029 Reforma - Bucareli | 1 / 34 | 0.91 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 1 / 28 | 0.89 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 27 | 0.79 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 1 / 16 | 0.78 | 0.00 | 0-2 |
| 119 Turín-Abraham González | 23 / 25 | 0.00 | 0.55 | 20-25 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.52 | 13-19 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 098 (30/30) a 020 (0/19)
2. Llevar **12 bicis** de 119 (23/25) a 003 (1/30)
3. Llevar **9 bicis** de 260 (18/19) a 029 (1/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1297 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
