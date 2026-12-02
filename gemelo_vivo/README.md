# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 21:14 (hora de Ciudad de México).

## Último pronóstico: 01/12 21:14 a 22:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 13 | 0.98 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 20 / 21 | 0.00 | 0.82 | 16-21 |
| 259 Tómas Alva Edison-Ponciano A | 21 / 22 | 0.00 | 0.81 | 19-22 |
| 450 Ramos Arizpe- Av México Teno | 26 / 27 | 0.00 | 0.80 | 24-27 |
| 116 Londres-Roma | 1 / 20 | 0.78 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.77 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 14 | 0.77 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.73 | 12-17 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 119 (20/21) a 086 (0/16)
2. Llevar **9 bicis** de 260 (16/17) a 003 (0/29)
3. Llevar **8 bicis** de 450 (26/27) a 085 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1072 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.237 | 0.081 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
