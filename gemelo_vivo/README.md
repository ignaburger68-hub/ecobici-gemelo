# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 22:00 (hora de Ciudad de México).

## Último pronóstico: 22/12 22:00 a 23:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.1 °C** · sin lluvia · viento 2 km/h · día hábil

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
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.85 | 16-20 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.83 | 11-16 |
| 115 Roma-Dinamarca | 2 / 25 | 0.69 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.60 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.59 | 7-11 |
| 029 Reforma - Bucareli | 27 / 32 | 0.00 | 0.50 | 26-32 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.35 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 26 / 34 | 0.00 | 0.28 | 24-34 |
| 255 José Rosas Moreno-Guillermo  | 30 / 34 | 0.00 | 0.24 | 29-34 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (14/16) a 026 (0/15)
2. Llevar **12 bicis** de 260 (19/20) a 115 (2/25)
3. Llevar **9 bicis** de 029 (27/32) a 008 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2563 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.187 | 0.108 |
| Persistencia | 0.183 | 0.096 |
| Persistencia 0/1 | 0.183 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
