# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 07:38 (hora de Ciudad de México).

## Último pronóstico: 16/12 07:38 a 08:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.96 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.95 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.89 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 7 / 11 | 0.00 | 0.71 | 7-11 |
| 010 Reforma - Ramírez | 2 / 25 | 0.61 | 0.00 | 1-11 |
| 020 Reforma- Río Támesis | 14 / 19 | 0.00 | 0.57 | 10-19 |
| 048 Independencia - Azueta | 10 / 11 | 0.08 | 0.54 | 2-10 |
| 008 Reforma - General Prim | 1 / 17 | 0.51 | 0.00 | 1-8 |
| 555 Ribera de San Cosme - Insurg | 13 / 33 | 0.48 | 0.00 | 0-11 |
| 118 Liverpool-Dinamarca | 8 / 17 | 0.00 | 0.48 | 11-17 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 020 (14/19) a 041 (2/29)
2. Llevar **8 bicis** de 118 (8/17) a 086 (1/14)
3. Llevar **6 bicis** de 113 (7/11) a 085 (3/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2075 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
