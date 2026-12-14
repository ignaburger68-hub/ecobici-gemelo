# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 07:47 (hora de Ciudad de México).

## Último pronóstico: 14/12 07:47 a 08:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 1 / 28 | 1.00 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 13-15 |
| 260 Av. Juárez-Balderas | 1 / 18 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 27 | 0.99 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 1 / 30 | 0.98 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.97 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 5 / 26 | 0.95 | 0.00 | 0-1 |
| 008 Reforma - General Prim | 0 / 17 | 0.94 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 0 / 24 | 0.94 | 0.00 | 0-11 |
| 029 Reforma - Bucareli | 29 / 30 | 0.00 | 0.93 | 22-30 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 113 (15/15) a 450 (1/28)
2. Llevar **20 bicis** de 029 (29/30) a 555 (1/30)
3. Llevar **14 bicis** de 117 (16/29) a 260 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1934 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
