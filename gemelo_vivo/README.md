# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 19:37 (hora de Ciudad de México).

## Último pronóstico: 08/12 19:36 a 20:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 1.00 | 26-31 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 113 General Prim-Versalles | 0 / 13 | 0.98 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.98 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.95 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 21 / 22 | 0.00 | 0.87 | 15-22 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.87 | 12-19 |
| 048 Independencia - Azueta | 9 / 10 | 0.02 | 0.81 | 5-10 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.77 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (31/31) a 115 (0/21)
2. Llevar **13 bicis** de 260 (20/20) a 020 (0/18)
3. Llevar **10 bicis** de 116 (18/19) a 114 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1567 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
