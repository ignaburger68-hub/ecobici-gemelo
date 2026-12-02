# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 19:16 (hora de Ciudad de México).

## Último pronóstico: 01/12 19:16 a 20:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 1.00 | 20-30 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.98 | 0.01 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.97 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 0 / 26 | 0.97 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 0 / 23 | 0.97 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (30/30) a 114 (0/19)
2. Llevar **12 bicis** de 260 (16/16) a 119 (0/22)
3. Llevar **10 bicis** de 450 (25/27) a 026 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1064 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.081 |
| Persistencia | 0.240 | 0.059 |
| Persistencia 0/1 | 0.240 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
