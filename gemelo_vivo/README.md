# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 08:10 (hora de Ciudad de México).

## Último pronóstico: 07/12 08:10 a 09:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 256 Gómez Farías-Sadi Carnot | 2 / 17 | 0.98 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 23 / 27 | 0.00 | 0.97 | 25-27 |
| 263 Sadi Carnot - Gómez Farias | 3 / 25 | 0.91 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 9 / 15 | 0.00 | 0.90 | 13-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.81 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 20 / 23 | 0.00 | 0.77 | 14-23 |
| 255 José Rosas Moreno-Guillermo  | 4 / 28 | 0.74 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 9 / 23 | 0.70 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.69 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (23/27) a 256 (2/17)
2. Llevar **17 bicis** de 118 (18/18) a 263 (3/25)
3. Llevar **9 bicis** de 113 (9/15) a 259 (9/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1447 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
