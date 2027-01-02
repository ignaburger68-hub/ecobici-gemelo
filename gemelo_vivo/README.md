# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 21:37 (hora de Ciudad de México).

## Último pronóstico: 01/01 21:37 a 22:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 0.99 | 26-27 |
| 010 Reforma - Ramírez | 1 / 25 | 0.80 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.70 | 13-17 |
| 260 Av. Juárez-Balderas | 12 / 13 | 0.00 | 0.69 | 8-13 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.65 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.40 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.33 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.29 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 9 / 11 | 0.00 | 0.29 | 7-11 |
| 041 Reforma - Av. de la Repúblic | 3 / 23 | 0.28 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 450 (27/27) a 010 (1/25)
2. Llevar **9 bicis** de 086 (16/17) a 270 (1/30)
3. Llevar **5 bicis** de 260 (12/13) a 041 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3274 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.159 | 0.087 |
| Persistencia 0/1 | 0.159 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
