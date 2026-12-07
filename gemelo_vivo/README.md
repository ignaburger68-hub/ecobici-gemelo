# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 08:39 (hora de Ciudad de México).

## Último pronóstico: 07/12 08:38 a 09:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 25 / 27 | 0.00 | 1.00 | 23-27 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.99 | 14-15 |
| 263 Sadi Carnot - Gómez Farias | 1 / 25 | 0.97 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.97 | 15-18 |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.97 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.96 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.95 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 2 / 29 | 0.90 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.89 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 1 / 32 | 0.88 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (25/27) a 256 (2/20)
2. Llevar **13 bicis** de 113 (13/15) a 263 (1/25)
3. Llevar **11 bicis** de 118 (17/18) a 086 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1449 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.217 | 0.096 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
