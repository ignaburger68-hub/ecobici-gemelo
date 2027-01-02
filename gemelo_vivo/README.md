# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 18:31 (hora de Ciudad de México).

## Último pronóstico: 01/01 18:31 a 19:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.74 | 12-17 |
| 450 Ramos Arizpe- Av México Teno | 23 / 26 | 0.00 | 0.57 | 21-26 |
| 555 Ribera de San Cosme - Insurg | 3 / 32 | 0.44 | 0.00 | 2-11 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.00 | 0.37 | 7-12 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.37 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 8 / 11 | 0.00 | 0.33 | 5-11 |
| 048 Independencia - Azueta | 3 / 10 | 0.18 | 0.02 | 1-7 |
| 008 Reforma - General Prim | 8 / 11 | 0.00 | 0.16 | 5-10 |
| 041 Reforma - Av. de la Repúblic | 3 / 24 | 0.16 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (16/17) a 010 (0/25)
2. Llevar **11 bicis** de 450 (23/26) a 555 (3/32)
3. Llevar **5 bicis** de 012 (10/12) a 270 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3261 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.160 | 0.087 |
| Persistencia 0/1 | 0.160 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
