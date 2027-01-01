# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 18:28 (hora de Ciudad de México).

## Último pronóstico: 31/12 18:28 a 19:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 12 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.96 | 0.00 | 0-9 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.90 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.78 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 2 / 13 | 0.77 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 1 / 32 | 0.61 | 0.00 | 0-8 |
| 008 Reforma - General Prim | 11 / 12 | 0.00 | 0.61 | 6-12 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.56 | 10-17 |
| 012 Río Lerma - Villalongín | 3 / 13 | 0.41 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (15/17) a 118 (0/19)
2. Llevar **11 bicis** de 003 (24/30) a 020 (1/20)
3. Llevar **5 bicis** de 008 (11/12) a 026 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3189 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
