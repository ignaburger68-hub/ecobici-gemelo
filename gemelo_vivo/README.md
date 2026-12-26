# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 18:59 (hora de Ciudad de México).

## Último pronóstico: 25/12 18:59 a 19:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.70 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.67 | 25-30 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.42 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 3 / 14 | 0.35 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.27 | 7-12 |
| 107-108 Tolsa-Balderas | 3 / 53 | 0.25 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 4 / 9 | 0.04 | 0.20 | 3-9 |
| 117 Londres-Nápoles | 6 / 28 | 0.14 | 0.00 | 1-8 |
| 010 Reforma - Ramírez | 5 / 25 | 0.10 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 270 (28/30) a 026 (0/14)
2. Llevar **5 bicis** de 085 (10/12) a 114 (2/23)
3. Llevar **6 bicis** de 270 (28/30) a 113 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2764 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.092 |
| Persistencia 0/1 | 0.172 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
