# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 20:11 (hora de Ciudad de México).

## Último pronóstico: 13/12 20:10 a 21:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 0.98 | 4-8 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.97 | 21-28 |
| 260 Av. Juárez-Balderas | 0 / 16 | 0.97 | 0.01 | 1-9 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.96 | 24-31 |
| 026 Reforma - Versalles | 8 / 11 | 0.03 | 0.60 | 4-11 |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.56 | 24-30 |
| 450 Ramos Arizpe- Av México Teno | 29 / 31 | 0.00 | 0.53 | 26-31 |
| 020 Reforma- Río Támesis | 13 / 17 | 0.00 | 0.51 | 10-17 |
| 086 Sullivan-Insurgentes | 2 / 13 | 0.42 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (28/28) a 260 (0/16)
2. Llevar **15 bicis** de 270 (31/31) a 107-108 (16/54)
3. Llevar **5 bicis** de 012 (13/13) a 086 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1915 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
