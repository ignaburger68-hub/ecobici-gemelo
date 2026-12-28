# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 16:31 (hora de Ciudad de México).

## Último pronóstico: 28/12 16:31 a 17:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 26-31 |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.98 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 0 / 9 | 0.97 | 0.03 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.83 | 22-28 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.77 | 0.04 | 1-12 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.76 | 0.01 | 0-5 |
| 026 Reforma - Versalles | 2 / 14 | 0.68 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.63 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 28 / 32 | 0.00 | 0.55 | 25-32 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 450 (31/31) a 041 (0/24)
2. Llevar **11 bicis** de 098 (27/28) a 256 (0/21)
3. Llevar **7 bicis** de 029 (28/32) a 026 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2967 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.106 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
