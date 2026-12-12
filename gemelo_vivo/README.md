# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 19:29 (hora de Ciudad de México).

## Último pronóstico: 11/12 19:29 a 20:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.97 | 28-33 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.96 | 17-20 |
| 270 De la República-Ponciano Arr | 29 / 30 | 0.00 | 0.95 | 25-30 |
| 048 Independencia - Azueta | 7 / 8 | 0.02 | 0.91 | 4-8 |
| 119 Turín-Abraham González | 21 / 22 | 0.00 | 0.91 | 17-22 |
| 086 Sullivan-Insurgentes | 13 / 14 | 0.01 | 0.85 | 7-14 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.78 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.73 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 24 / 32 | 0.00 | 0.66 | 24-32 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (31/33) a 115 (0/22)
2. Llevar **13 bicis** de 260 (19/20) a 020 (2/23)
3. Llevar **9 bicis** de 270 (29/30) a 012 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1781 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
