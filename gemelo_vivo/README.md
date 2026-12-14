# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 18:02 (hora de Ciudad de México).

## Último pronóstico: 13/12 18:02 a 19:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 1.00 | 24-28 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.97 | 13-20 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.93 | 20-30 |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 0.90 | 24-30 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.81 | 25-30 |
| 048 Independencia - Azueta | 7 / 8 | 0.04 | 0.81 | 3-8 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.75 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.69 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.59 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (28/28) a 085 (1/14)
2. Llevar **10 bicis** de 555 (29/30) a 008 (1/17)
3. Llevar **11 bicis** de 270 (31/31) a 255 (1/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1906 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
