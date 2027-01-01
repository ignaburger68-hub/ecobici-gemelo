# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 11:50 (hora de Ciudad de México).

## Último pronóstico: 01/01 11:49 a 12:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.99 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.98 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.69 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 11 | 0.65 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 11 / 12 | 0.00 | 0.52 | 8-12 |
| 010 Reforma - Ramírez | 2 / 25 | 0.42 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.25 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (11/12) a 041 (0/24)
2. Llevar **8 bicis** de 086 (14/17) a 270 (0/30)
3. Llevar **6 bicis** de 114 (17/22) a 085 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3233 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.173 | 0.106 |
| Persistencia | 0.161 | 0.087 |
| Persistencia 0/1 | 0.161 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
