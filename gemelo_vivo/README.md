# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 17:40 (hora de Ciudad de México).

## Último pronóstico: 02/12 17:40 a 18:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 9 | 1.00 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 14 / 14 | 0.00 | 1.00 | 9-14 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.98 | 11-20 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.95 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 24 / 26 | 0.00 | 0.94 | 20-26 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.93 | 0.00 | 0-9 |
| 026 Reforma - Versalles | 1 / 9 | 0.93 | 0.02 | 0-4 |
| 115 Roma-Dinamarca | 4 / 20 | 0.92 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.90 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.19 | 0.89 | 0-11 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (14/14) a 115 (4/20)
2. Llevar **18 bicis** de 555 (24/26) a 117 (3/28)
3. Llevar **8 bicis** de 116 (21/21) a 012 (0/9)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1128 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.238 | 0.084 |
| Persistencia | 0.240 | 0.062 |
| Persistencia 0/1 | 0.240 | 0.062 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
