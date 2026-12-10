# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 18:43 (hora de Ciudad de México).

## Último pronóstico: 09/12 18:42 a 19:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.99 | 14-19 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.98 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 28 | 0.97 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 1 / 8 | 0.97 | 0.03 | 0-4 |
| 031 Hamburgo - Insurgentes | 1 / 28 | 0.96 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 1 / 28 | 0.94 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 10 | 0.92 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 14 | 0.91 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 16 | 0.89 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 1 / 24 | 0.80 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (17/19) a 031 (1/28)
2. Llevar **15 bicis** de 555 (18/31) a 117 (1/28)
3. Llevar **10 bicis** de 450 (12/28) a 020 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1635 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.083 |
| Persistencia 0/1 | 0.211 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
