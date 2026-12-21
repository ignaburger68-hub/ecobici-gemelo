# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 16:38 (hora de Ciudad de México).

## Último pronóstico: 21/12 16:38 a 17:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.99 | 11-15 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.01 | 0.98 | 6-12 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.97 | 11-18 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.96 | 0.00 | 0-8 |
| 255 José Rosas Moreno-Guillermo  | 2 / 35 | 0.69 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 3 / 23 | 0.61 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 9 / 12 | 0.01 | 0.55 | 5-12 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 086 (14/15) a 010 (0/25)
2. Llevar **10 bicis** de 029 (30/30) a 026 (0/15)
3. Llevar **7 bicis** de 012 (12/12) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2470 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
