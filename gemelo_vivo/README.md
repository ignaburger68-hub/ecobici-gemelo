# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 06:49 (hora de Ciudad de México).

## Último pronóstico: 24/12 06:49 a 07:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.96 | 0.00 | 1-6 |
| 026 Reforma - Versalles | 0 / 12 | 0.94 | 0.00 | 1-6 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.56 | 5-9 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.47 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 1 / 15 | 0.41 | 0.00 | 1-6 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.39 | 13-16 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.34 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.31 | 23-29 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.30 | 18-27 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 048 (8/9) a 112 (0/22)
2. Llevar **8 bicis** de 008 (14/16) a 086 (4/17)
3. Llevar **6 bicis** de 270 (27/30) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2642 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.184 | 0.108 |
| Persistencia | 0.179 | 0.095 |
| Persistencia 0/1 | 0.179 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
