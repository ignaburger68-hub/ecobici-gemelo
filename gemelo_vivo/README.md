# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 08:08 (hora de Ciudad de México).

## Último pronóstico: 02/12 08:08 a 09:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 29 | 1.00 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 1.00 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 13 | 0.98 | 0.02 | 1-8 |
| 260 Av. Juárez-Balderas | 1 / 16 | 0.94 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 8 / 45 | 0.92 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.92 | 0.00 | 1-10 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.90 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 2 / 10 | 0.87 | 0.02 | 0-4 |
| 048 Independencia - Azueta | 2 / 9 | 0.86 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.85 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (9/14) a 555 (0/29)
2. Llevar **12 bicis** de 029 (20/30) a 107-108 (8/45)
3. Llevar **9 bicis** de 116 (12/19) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1088 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.036 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.238 | 0.061 |
| Persistencia 0/1 | 0.238 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
