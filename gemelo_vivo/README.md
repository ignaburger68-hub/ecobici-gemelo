# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 18:57 (hora de Ciudad de México).

## Último pronóstico: 09/12 18:57 a 19:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 7 | 0.92 | 0.10 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 10 | 0.90 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 16 | 0.88 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.84 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 2 / 28 | 0.83 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.81 | 14-19 |
| 031 Hamburgo - Insurgentes | 2 / 28 | 0.73 | 0.00 | 0-9 |
| 555 Ribera de San Cosme - Insurg | 22 / 32 | 0.00 | 0.69 | 25-32 |
| 008 Reforma - General Prim | 3 / 14 | 0.62 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 555 (22/32) a 115 (2/16)
2. Llevar **12 bicis** de 260 (16/19) a 117 (2/28)
3. Llevar **12 bicis** de 450 (16/28) a 020 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1636 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
