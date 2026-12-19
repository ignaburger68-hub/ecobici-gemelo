# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 14:40 (hora de Ciudad de México).

## Último pronóstico: 19/12 14:40 a 15:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.98 | 13-20 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.96 | 0.00 | 0-8 |
| 555 Ribera de San Cosme - Insurg | 35 / 35 | 0.00 | 0.94 | 25-35 |
| 107-108 Tolsa-Balderas | 1 / 59 | 0.86 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 1 / 27 | 0.82 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 15 | 0.78 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 14 | 0.75 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.74 | 22-29 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (20/20) a 086 (0/16)
2. Llevar **14 bicis** de 555 (35/35) a 107-108 (1/59)
3. Llevar **12 bicis** de 114 (21/21) a 010 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2320 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
