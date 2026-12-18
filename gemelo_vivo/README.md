# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 16:33 (hora de Ciudad de México).

## Último pronóstico: 18/12 16:33 a 17:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.99 | 13-16 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.94 | 0.01 | 0-7 |
| 010 Reforma - Ramírez | 2 / 23 | 0.83 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 31 / 32 | 0.00 | 0.81 | 19-30 |
| 008 Reforma - General Prim | 1 / 14 | 0.80 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.76 | 15-20 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.73 | 0.01 | 0-8 |
| 115 Roma-Dinamarca | 3 / 23 | 0.71 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 12 | 0.68 | 0.02 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 18 | 0.65 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 086 (14/16) a 010 (2/23)
2. Llevar **11 bicis** de 260 (15/20) a 115 (3/23)
3. Llevar **7 bicis** de 031 (31/32) a 008 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2256 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
