# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 17:12 (hora de Ciudad de México).

## Último pronóstico: 16/12 17:12 a 18:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 13-16 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.98 | 0.00 | 1-10 |
| 048 Independencia - Azueta | 0 / 10 | 0.97 | 0.06 | 0-7 |
| 115 Roma-Dinamarca | 1 / 22 | 0.96 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.96 | 0.00 | 0-9 |
| 010 Reforma - Ramírez | 2 / 26 | 0.95 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 37 / 37 | 0.00 | 0.84 | 25-36 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.81 | 0.01 | 0-6 |
| 008 Reforma - General Prim | 2 / 17 | 0.80 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 10 / 12 | 0.01 | 0.71 | 6-12 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 086 (16/16) a 010 (2/26)
2. Llevar **15 bicis** de 029 (25/33) a 115 (1/22)
3. Llevar **13 bicis** de 031 (37/37) a 041 (0/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2115 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
