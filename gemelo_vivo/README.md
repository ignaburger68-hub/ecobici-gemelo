# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 19:56 (hora de Ciudad de México).

## Último pronóstico: 23/12 19:56 a 20:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 29-33 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 020 Reforma- Río Támesis | 22 / 22 | 0.00 | 0.99 | 18-22 |
| 026 Reforma - Versalles | 3 / 12 | 0.44 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 2 / 14 | 0.42 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.35 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 8 / 13 | 0.01 | 0.23 | 5-12 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (31/31) a 256 (2/22)
2. Llevar **16 bicis** de 029 (33/33) a 098 (3/30)
3. Llevar **12 bicis** de 260 (21/21) a 010 (7/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2626 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.180 | 0.095 |
| Persistencia 0/1 | 0.180 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
