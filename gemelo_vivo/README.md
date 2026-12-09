# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 16:44 (hora de Ciudad de México).

## Último pronóstico: 09/12 16:44 a 17:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 27 | 0.99 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 0 / 8 | 0.99 | 0.06 | 0-6 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.96 | 13-21 |
| 086 Sullivan-Insurgentes | 9 / 10 | 0.05 | 0.92 | 4-10 |
| 118 Liverpool-Dinamarca | 1 / 15 | 0.89 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 22 | 0.89 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 2 / 11 | 0.88 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 16 | 0.87 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.86 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 1 / 27 | 0.81 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (9/10) a 010 (2/22)
2. Llevar **12 bicis** de 114 (22/22) a 270 (0/27)
3. Llevar **10 bicis** de 107-108 (30/56) a 115 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1627 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.082 |
| Persistencia 0/1 | 0.210 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
