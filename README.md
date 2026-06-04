# Analisis_ConnectaTel

OBJETIVO DEL PROYECTO

El objetivo de este proyecto es analizar el comportamiento de los clientes de ConnectaTel a partir de sus patrones de uso (llamadas, mensajes y minutos de llamada) para identificar segmentos de usuarios, detectar outliers y generar insights accionables que apoyen la toma de decisiones de negocio.

# Datasets utilizados

El proyecto utiliza tres archivos CSV proporcionados por ConnectaTel:

- Plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
- Users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
- Usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).

# Calidad de Datos
## Variable Age
Hallazgos importantes:
Se detectó el valor -999, el cual es un sentinel que representa datos faltantes.
Este valor no es una edad real y distorsiona completamente las estadísticas descriptivas

## Variable city
96 registros (≈2.4%) contienen el valor "?", considerado un valor faltante codificado (sentinel).
Se recomienda tratarlo como NaN o categoría "Desconocidos".

## Variable reg_date
Se detectaron 40 registros con el año 2026 (≈1%), lo cual es inconsistente con datos históricos.
Representa un error de calidad de datos y tambien se encontro regristros correspondientes del año 2022 y 2023, lo cual se esperaba que sean solo correspondiente al año 2024.

# Hallazgos principales
1. Comportamiento de uso
## cant_mensajes:
Media: 5.52 mensajes
Máximo: 17 mensajes
Mayoría: Entre 1-6 mensajes (uso bajo)
Conclusión: Usuarios no son muy activos en mensajería

## cant_llamadas:
Media: 4.48 llamadas
Máximo: 15 llamadas
Mayoría: Entre 2-6 llamadas
Conclusión: Uso moderado y estable

## cant_minutos_llamada:
Media: 23.32 minutos
Máximo: 155.69 minutos
Rango principal: 10-40 minutos
Conclusión: Mucha variabilidad

2. Distribución demográfica
## Por edad:
Usuarios jóvenes (20-50): Prefieren plan Básico
Usuarios mayores (50+): Más propensos a Premium
Conclusión: La edad influye en la decisión de compra

## Por ciudad:
Datos incompletos pero distribuidos
Necesita investigación adicional

## Conclusión
El negocio tiene una base sólida de usuarios adultos con comportamiento estable. Existe potencial significativo en:

- Retener a usuarios de alto valor con beneficios exclusivos
- Capturar mercado joven con estrategia agresiva
- Optimizar plans según perfiles de uso






