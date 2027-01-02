# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 19:28 (hora de Ciudad de México).

## Último pronóstico: 01/01 19:28 a 20:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 34 / 35 | 0.00 | 0.73 | 30-35 |
| 085 Rosas Moreno - Sullivan | 10 / 11 | 0.00 | 0.66 | 8-11 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.61 | 13-17 |
| 012 Río Lerma - Villalongín | 11 / 12 | 0.00 | 0.59 | 8-12 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.52 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 24 / 27 | 0.00 | 0.37 | 20-27 |
| 260 Av. Juárez-Balderas | 10 / 14 | 0.00 | 0.28 | 8-14 |
| 555 Ribera de San Cosme - Insurg | 6 / 33 | 0.20 | 0.00 | 0-10 |
| 008 Reforma - General Prim | 7 / 10 | 0.00 | 0.16 | 5-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 031 (34/35) a 010 (0/25)
2. Llevar **9 bicis** de 086 (15/17) a 270 (2/30)
3. Llevar **5 bicis** de 085 (10/11) a 555 (6/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3265 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
