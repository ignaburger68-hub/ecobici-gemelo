# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 17:45 (hora de Ciudad de México).

## Último pronóstico: 23/12 17:45 a 18:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 18-20 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 116 Londres-Roma | 0 / 23 | 0.98 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 32 / 32 | 0.00 | 0.97 | 21-31 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.90 | 30-33 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.90 | 0.00 | 3-16 |
| 255 José Rosas Moreno-Guillermo  | 1 / 35 | 0.87 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 14 / 17 | 0.00 | 0.82 | 10-17 |
| 555 Ribera de San Cosme - Insurg | 14 / 31 | 0.00 | 0.78 | 25-31 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 450 (30/30) a 118 (0/18)
2. Llevar **17 bicis** de 260 (20/20) a 116 (0/23)
3. Llevar **13 bicis** de 555 (14/31) a 255 (1/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2617 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
