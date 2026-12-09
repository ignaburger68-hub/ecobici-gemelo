# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 14:22 (hora de Ciudad de México).

## Último pronóstico: 09/12 14:22 a 15:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 116 Londres-Roma | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 1-10 |
| 026 Reforma - Versalles | 8 / 11 | 0.01 | 0.70 | 4-11 |
| 086 Sullivan-Insurgentes | 6 / 10 | 0.03 | 0.68 | 5-10 |
| 048 Independencia - Azueta | 3 / 9 | 0.64 | 0.05 | 0-6 |
| 260 Av. Juárez-Balderas | 14 / 19 | 0.00 | 0.57 | 11-19 |
| 113 General Prim-Versalles | 8 / 11 | 0.03 | 0.55 | 4-11 |
| 255 José Rosas Moreno-Guillermo  | 2 / 28 | 0.50 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 4 / 19 | 0.49 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (18/18) a 041 (0/29)
2. Llevar **8 bicis** de 260 (14/19) a 263 (0/27)
3. Llevar **5 bicis** de 026 (8/11) a 256 (4/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1617 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
