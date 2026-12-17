# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 19:06 (hora de Ciudad de México).

## Último pronóstico: 16/12 19:06 a 20:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 1.00 | 24-27 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 555 Ribera de San Cosme - Insurg | 32 / 34 | 0.00 | 1.00 | 31-34 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 12-16 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 1.00 | 26-29 |
| 113 General Prim-Versalles | 0 / 11 | 0.99 | 0.04 | 0-8 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.97 | 7-10 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 26 | 0.00 | 0.86 | 22-26 |
| 003 Reforma - Insurgentes | 26 / 29 | 0.00 | 0.77 | 22-29 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (33/33) a 115 (3/20)
2. Llevar **11 bicis** de 555 (32/34) a 113 (0/11)
3. Llevar **12 bicis** de 260 (21/21) a 008 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2123 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.094 |
| Persistencia 0/1 | 0.197 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
