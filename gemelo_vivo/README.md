# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 12:36 (hora de Ciudad de México).

## Último pronóstico: 01/12 12:35 a 13:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.0 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.98 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.97 | 9-15 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.91 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.88 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.86 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.82 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 3 / 29 | 0.82 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.78 | 9-15 |
| 048 Independencia - Azueta | 1 / 10 | 0.74 | 0.02 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 026 (15/15) a 555 (2/33)
2. Llevar **9 bicis** de 113 (14/15) a 270 (3/29)
3. Llevar **12 bicis** de 114 (18/20) a 256 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1036 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.060 |
| Persistencia 0/1 | 0.238 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
