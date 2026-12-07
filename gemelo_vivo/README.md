# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 10:18 (hora de Ciudad de México).

## Último pronóstico: 07/12 10:18 a 11:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 1.00 | 9-12 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 1.00 | 19-22 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 0 / 32 | 0.98 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 0 / 30 | 0.98 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.97 | 13-17 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.93 | 15-18 |
| 031 Hamburgo - Insurgentes | 30 / 32 | 0.00 | 0.79 | 27-32 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 117 (30/30) a 555 (0/32)
2. Llevar **10 bicis** de 114 (22/22) a 086 (0/17)
3. Llevar **9 bicis** de 113 (12/12) a 256 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1456 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.217 | 0.095 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
