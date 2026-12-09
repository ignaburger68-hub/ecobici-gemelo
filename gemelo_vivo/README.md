# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 18:39 (hora de Ciudad de México).

## Último pronóstico: 08/12 18:39 a 19:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 31-34 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.99 | 9-18 |
| 555 Ribera de San Cosme - Insurg | 26 / 31 | 0.00 | 0.98 | 28-31 |
| 117 Londres-Nápoles | 1 / 29 | 0.87 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 1 / 21 | 0.86 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 15 | 0.84 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.77 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 4 / 30 | 0.70 | 0.00 | 0-9 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.65 | 0.01 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 029 (34/34) a 117 (1/29)
2. Llevar **16 bicis** de 260 (19/19) a 115 (1/21)
3. Llevar **20 bicis** de 555 (26/31) a 031 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1563 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
