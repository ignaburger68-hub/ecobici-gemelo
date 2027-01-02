# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 18:46 (hora de Ciudad de México).

## Último pronóstico: 01/01 18:45 a 19:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 34 / 35 | 0.00 | 0.67 | 30-35 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.65 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.49 | 0.00 | 0-10 |
| 085 Rosas Moreno - Sullivan | 10 / 11 | 0.00 | 0.48 | 7-11 |
| 026 Reforma - Versalles | 8 / 11 | 0.01 | 0.34 | 5-11 |
| 041 Reforma - Av. de la Repúblic | 2 / 24 | 0.33 | 0.00 | 1-8 |
| 450 Ramos Arizpe- Av México Teno | 24 / 27 | 0.00 | 0.30 | 21-27 |
| 086 Sullivan-Insurgentes | 13 / 17 | 0.00 | 0.22 | 10-17 |
| 008 Reforma - General Prim | 8 / 11 | 0.00 | 0.15 | 5-10 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 031 (34/35) a 010 (0/24)
2. Llevar **10 bicis** de 450 (24/27) a 270 (1/30)
3. Llevar **7 bicis** de 086 (13/17) a 555 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3262 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
