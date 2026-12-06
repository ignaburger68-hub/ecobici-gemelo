# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 17:55 (hora de Ciudad de México).

## Último pronóstico: 06/12 17:55 a 18:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.77 | 0.00 | 0-3 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.76 | 14-22 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.69 | 9-15 |
| 031 Hamburgo - Insurgentes | 3 / 34 | 0.68 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.59 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 2 / 16 | 0.58 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 28 / 31 | 0.00 | 0.55 | 24-31 |
| 112 Av. Morelos-Abraham González | 5 / 20 | 0.51 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 2 / 29 | 0.46 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 3 / 27 | 0.38 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (28/31) a 031 (3/34)
2. Llevar **7 bicis** de 116 (22/23) a 085 (1/14)
3. Llevar **7 bicis** de 113 (14/15) a 112 (5/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1416 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
