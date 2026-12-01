# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 12:50 (hora de Ciudad de México).

## Último pronóstico: 01/12 12:50 a 13:50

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
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.97 | 10-15 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.97 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.91 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.90 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 29 | 0.88 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.81 | 0.00 | 1-9 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.78 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 256 (0/21)
2. Llevar **9 bicis** de 026 (15/15) a 555 (2/33)
3. Llevar **12 bicis** de 114 (18/20) a 041 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1037 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.060 |
| Persistencia 0/1 | 0.237 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
