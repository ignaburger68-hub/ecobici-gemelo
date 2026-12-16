# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 16:15 (hora de Ciudad de México).

## Último pronóstico: 16/12 16:15 a 17:15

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
| 012 Río Lerma - Villalongín | 12 / 12 | 0.01 | 0.98 | 6-12 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.96 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.94 | 10-13 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.87 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 27 | 0.84 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 11 / 17 | 0.00 | 0.82 | 13-17 |
| 008 Reforma - General Prim | 1 / 17 | 0.80 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.77 | 0.01 | 0-5 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.76 | 26-33 |
| 026 Reforma - Versalles | 1 / 15 | 0.74 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (11/17) a 041 (0/29)
2. Llevar **9 bicis** de 113 (12/13) a 115 (3/23)
3. Llevar **15 bicis** de 029 (31/33) a 010 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2111 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
