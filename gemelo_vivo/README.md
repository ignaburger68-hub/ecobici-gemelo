# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 17:36 (hora de Ciudad de México).

## Último pronóstico: 01/12 17:36 a 18:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 1.00 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 12 | 1.00 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 1 / 25 | 0.98 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.89 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 14 | 0.85 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 2 / 14 | 0.85 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 29 | 0.83 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 3 / 14 | 0.78 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 6 / 9 | 0.03 | 0.64 | 4-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (15/30) a 117 (1/25)
2. Llevar **7 bicis** de 260 (7/17) a 012 (0/12)
3. Llevar **10 bicis** de 107-108 (17/55) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1057 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.081 |
| Persistencia | 0.237 | 0.059 |
| Persistencia 0/1 | 0.237 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
