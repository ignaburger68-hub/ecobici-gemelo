# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 08:07 (hora de Ciudad de México).

## Último pronóstico: 16/12 08:07 a 09:07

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
| 085 Rosas Moreno - Sullivan | 0 / 10 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 1 / 30 | 1.00 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 003 Reforma - Insurgentes | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.98 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 5 / 31 | 0.96 | 0.00 | 0-1 |
| 259 Tómas Alva Edison-Ponciano A | 7 / 27 | 0.91 | 0.00 | 0-1 |
| 256 Gómez Farías-Sadi Carnot | 7 / 21 | 0.86 | 0.00 | 0-3 |
| 107-108 Tolsa-Balderas | 12 / 56 | 0.74 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 098 (29/31) a 555 (1/30)
2. Llevar **10 bicis** de 113 (11/11) a 085 (0/10)
3. Llevar **12 bicis** de 118 (14/18) a 041 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2077 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
