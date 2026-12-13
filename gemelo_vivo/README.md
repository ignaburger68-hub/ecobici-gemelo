# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 17:32 (hora de Ciudad de México).

## Último pronóstico: 13/12 17:32 a 18:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.98 | 13-20 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.96 | 21-28 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.94 | 24-31 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.92 | 16-29 |
| 008 Reforma - General Prim | 1 / 17 | 0.81 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 0.79 | 21-30 |
| 026 Reforma - Versalles | 1 / 11 | 0.75 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 7 / 8 | 0.06 | 0.74 | 2-8 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.72 | 20-25 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.53 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (28/28) a 008 (1/17)
2. Llevar **6 bicis** de 116 (20/20) a 026 (1/11)
3. Llevar **7 bicis** de 555 (29/30) a 085 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1904 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
