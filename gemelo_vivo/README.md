# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 15:52 (hora de Ciudad de México).

## Último pronóstico: 31/12 15:51 a 16:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.01 | 1-8 |
| 555 Ribera de San Cosme - Insurg | 33 / 35 | 0.00 | 0.89 | 25-35 |
| 010 Reforma - Ramírez | 1 / 25 | 0.69 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.58 | 0.01 | 0-7 |
| 116 Londres-Roma | 3 / 22 | 0.47 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 13 / 17 | 0.00 | 0.47 | 10-17 |
| 048 Independencia - Azueta | 7 / 10 | 0.02 | 0.45 | 4-10 |
| 260 Av. Juárez-Balderas | 9 / 15 | 0.00 | 0.42 | 7-15 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.38 | 0.00 | 1-8 |
| 115 Roma-Dinamarca | 3 / 22 | 0.36 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 555 (33/35) a 026 (0/13)
2. Llevar **7 bicis** de 086 (13/17) a 010 (1/25)
3. Llevar **5 bicis** de 260 (9/15) a 116 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3178 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
