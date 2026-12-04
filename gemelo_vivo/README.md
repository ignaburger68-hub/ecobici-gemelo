# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 17:28 (hora de Ciudad de México).

## Último pronóstico: 04/12 17:28 a 18:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 5-9 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.96 | 27-33 |
| 086 Sullivan-Insurgentes | 13 / 14 | 0.04 | 0.95 | 4-13 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.95 | 0.00 | 0-9 |
| 010 Reforma - Ramírez | 1 / 22 | 0.95 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 11 | 0.82 | 0.03 | 0-8 |
| 255 José Rosas Moreno-Guillermo  | 1 / 26 | 0.81 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 8 / 23 | 0.74 | 0.00 | 0-5 |
| 116 Londres-Roma | 14 / 16 | 0.01 | 0.67 | 6-15 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (32/33) a 010 (1/22)
2. Llevar **8 bicis** de 048 (9/9) a 085 (0/13)
3. Llevar **9 bicis** de 086 (13/14) a 115 (8/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1270 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.220 | 0.095 |
| Persistencia | 0.221 | 0.079 |
| Persistencia 0/1 | 0.221 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
