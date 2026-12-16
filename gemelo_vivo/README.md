# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 16:29 (hora de Ciudad de México).

## Último pronóstico: 16/12 16:29 a 17:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.4 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.97 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 0 / 15 | 0.97 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 23 | 0.91 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 10 / 16 | 0.00 | 0.81 | 12-16 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.77 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.77 | 0.01 | 0-6 |
| 031 Hamburgo - Insurgentes | 36 / 37 | 0.00 | 0.72 | 24-35 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.01 | 0.68 | 6-13 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (13/13) a 115 (1/23)
2. Llevar **9 bicis** de 086 (10/16) a 041 (0/30)
3. Llevar **8 bicis** de 031 (36/37) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2112 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
