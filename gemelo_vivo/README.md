# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 17:07 (hora de Ciudad de México).

## Último pronóstico: 21/12 17:07 a 18:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 255 José Rosas Moreno-Guillermo  | 0 / 34 | 0.99 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-10 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.98 | 24-28 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.95 | 10-18 |
| 260 Av. Juárez-Balderas | 15 / 18 | 0.00 | 0.94 | 16-18 |
| 010 Reforma - Ramírez | 2 / 25 | 0.89 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 23 | 0.87 | 0.00 | 1-8 |
| 008 Reforma - General Prim | 1 / 15 | 0.87 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 11 / 12 | 0.02 | 0.84 | 6-12 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 029 (27/28) a 041 (0/30)
2. Llevar **13 bicis** de 086 (15/15) a 010 (2/25)
3. Llevar **13 bicis** de 260 (15/18) a 255 (0/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2472 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
