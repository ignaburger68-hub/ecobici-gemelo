# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 21:07 (hora de Ciudad de México).

## Último pronóstico: 31/12 21:07 a 22:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 1 / 12 | 0.62 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.45 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.43 | 12-17 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.42 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.37 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.37 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.26 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (15/17) a 270 (0/31)
2. Llevar **6 bicis** de 260 (9/14) a 010 (0/24)
3. Llevar **5 bicis** de 555 (22/33) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3200 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.088 |
| Persistencia 0/1 | 0.162 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
