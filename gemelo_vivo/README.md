# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 19:57 (hora de Ciudad de México).

## Último pronóstico: 01/01 19:57 a 20:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.0 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 11 / 11 | 0.00 | 0.99 | 8-11 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.97 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 0.81 | 9-14 |
| 555 Ribera de San Cosme - Insurg | 4 / 32 | 0.63 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.62 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 16 / 18 | 0.00 | 0.43 | 14-18 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.00 | 0.35 | 8-12 |
| 450 Ramos Arizpe- Av México Teno | 25 / 27 | 0.00 | 0.22 | 20-27 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (16/16) a 010 (0/25)
2. Llevar **8 bicis** de 260 (13/14) a 041 (0/24)
3. Llevar **7 bicis** de 085 (11/11) a 555 (4/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3267 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
