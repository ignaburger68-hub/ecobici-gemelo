# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 19:00 (hora de Ciudad de México).

## Último pronóstico: 01/01 19:00 a 20:00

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
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.98 | 31-35 |
| 085 Rosas Moreno - Sullivan | 10 / 11 | 0.00 | 0.64 | 8-11 |
| 450 Ramos Arizpe- Av México Teno | 23 / 26 | 0.00 | 0.43 | 20-25 |
| 041 Reforma - Av. de la Repúblic | 2 / 24 | 0.42 | 0.00 | 1-7 |
| 260 Av. Juárez-Balderas | 9 / 13 | 0.00 | 0.36 | 8-13 |
| 008 Reforma - General Prim | 8 / 10 | 0.00 | 0.34 | 5-10 |
| 086 Sullivan-Insurgentes | 12 / 17 | 0.00 | 0.20 | 10-17 |
| 255 José Rosas Moreno-Guillermo  | 3 / 34 | 0.20 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 4 / 30 | 0.19 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 031 (35/35) a 010 (0/24)
2. Llevar **9 bicis** de 450 (23/26) a 041 (2/24)
3. Llevar **5 bicis** de 085 (10/11) a 270 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3263 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
