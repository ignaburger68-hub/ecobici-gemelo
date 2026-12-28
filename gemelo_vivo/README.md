# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 17:00 (hora de Ciudad de México).

## Último pronóstico: 28/12 17:00 a 18:00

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
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 26-31 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.98 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.94 | 29-33 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.75 | 23-28 |
| 048 Independencia - Azueta | 1 / 9 | 0.65 | 0.07 | 1-7 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.58 | 0.03 | 1-8 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.51 | 8-14 |
| 041 Reforma - Av. de la Repúblic | 4 / 24 | 0.44 | 0.00 | 1-9 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.42 | 0.00 | 1-7 |
| 031 Hamburgo - Insurgentes | 27 / 33 | 0.00 | 0.36 | 23-33 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (32/33) a 256 (0/21)
2. Llevar **11 bicis** de 450 (31/31) a 041 (4/24)
3. Llevar **4 bicis** de 098 (27/28) a 085 (2/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2969 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
