# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 19:51 (hora de Ciudad de México).

## Último pronóstico: 08/12 19:51 a 20:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.99 | 25-31 |
| 008 Reforma - General Prim | 0 / 14 | 0.97 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 0 / 13 | 0.97 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.93 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 1 / 29 | 0.89 | 0.00 | 0-5 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.85 | 13-19 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.75 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.75 | 0.01 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 25 / 28 | 0.00 | 0.75 | 24-28 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (31/31) a 117 (1/29)
2. Llevar **13 bicis** de 260 (20/20) a 020 (1/18)
3. Llevar **10 bicis** de 116 (18/19) a 114 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1568 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
