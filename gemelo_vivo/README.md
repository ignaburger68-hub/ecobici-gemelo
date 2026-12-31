# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 07:18 (hora de Ciudad de México).

## Último pronóstico: 31/12 07:18 a 08:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.5 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.59 | 0.00 | 0-4 |
| 116 Londres-Roma | 2 / 21 | 0.39 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 5 / 17 | 0.31 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 9 / 11 | 0.01 | 0.28 | 4-10 |
| 270 De la República-Ponciano Arr | 6 / 31 | 0.20 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 5 / 27 | 0.16 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 5 / 26 | 0.14 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 3 / 14 | 0.06 | 0.00 | 2-8 |
| 048 Independencia - Azueta | 5 / 10 | 0.05 | 0.00 | 2-6 |

### Plan recomendado del camión

1. Llevar **3 bicis** de 085 (9/11) a 114 (0/23)
2. Llevar **9 bicis** de 003 (23/27) a 112 (2/23)
3. Llevar **5 bicis** de 008 (9/14) a 086 (5/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3142 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
