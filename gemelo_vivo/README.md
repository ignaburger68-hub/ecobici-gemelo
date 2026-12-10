# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 22:32 (hora de Ciudad de México).

## Último pronóstico: 09/12 22:32 a 23:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 15 | 1.00 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 0 / 11 | 1.00 | 0.00 | 0-1 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.99 | 26-32 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 0.95 | 11-17 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.01 | 0.95 | 7-13 |
| 115 Roma-Dinamarca | 1 / 23 | 0.80 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 1 / 16 | 0.71 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.62 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 27 / 29 | 0.00 | 0.61 | 26-29 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 555 (32/32) a 026 (0/15)
2. Llevar **6 bicis** de 086 (13/13) a 012 (0/11)
3. Llevar **7 bicis** de 260 (17/17) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1651 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.211 | 0.083 |
| Persistencia 0/1 | 0.211 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
