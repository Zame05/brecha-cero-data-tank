# 🦈 [Brecha cero] · Data Tank Medellín

> ✏️ **Instrucciones:** este README es la cara de su proyecto. Reemplacen todo lo que está entre [corchetes]. Para editar: clic en el lápiz ✏️ arriba a la derecha › escriban › **Commit changes**. Borren este recuadro cuando terminen.

**Encargo:** [Saber 11]
**Equipo:** [@zame05 (Capitán del repo) · @juliansabogalingenieria-spec (Domador de la IA) · @MaaCamii (Analista) · @jonathanbedoya117 (Anfitrión)]
**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026

## ❓ La pregunta
[¿Qué factores del entorno afectan el resultado de las saber pro? Una sola pregunta, clara.]

## 💡 El hallazgo
[En esta muestra del Saber 11 (no Saber Pro), el puntaje se asocia sobre todo con la educación de los padres, la edad, la jornada y las condiciones económicas del hogar, mientras que la diferencia entre colegios oficiales y no oficiales es pequeña, sin que esto demuestre causalidad."]

![Nuestro gráfico](modelo/[nombre-del-grafico].png)

## 🤖 El modelo
- **Ruta:** [🌱 Semilla (Sheets) · 🌿 Brote (Python) · 🌳 Árbol]
- **Qué predice:** [el puntaje global del Saber 11 (0 a 500) de un estudiante en la muestra de Medellín 2022.]
- **Con qué pistas:** [educación de la madre y del padre, estrato, personas y cuartos en el hogar, internet, computador, automóvil, lavadora, edad, género, jornada y características del colegio]
- **Qué tan bien funciona:** [se equivoca en promedio 35 puntos / su AUC es ___ / su R² es 0,30, medido con datos que el modelo no usó para ajustarse (validación cruzada en 5 partes). Predecir siempre el promedio se equivoca en 42 puntos, así que mejora, pero no sirve para decidir sobre un estudiante individual.___]
- **Archivos:** [enlace a la hoja o el notebook en la carpeta `modelo/`]

## ✅ IA y verificación
- **Lo que hizo Claude:** [explicó las columnas, eliminó 930 filas repetidas (quedaron 9.070), comparó promedios por grupo y ajustó una regresión lineal para ver qué factores se asocian con el puntaje.]
- **Lo que verificamos nosotros:** [El puntaje promedio de la jornada completa es 296 y el de la nocturna 209. y se realizó comprobando los datos en la tabla de excel que se realiza la limpieza]

## 📣 Nuestra recomendación
[La ciudad debería probar primero, a pequeña escala, un programa de refuerzo para estudiantes de jornada nocturna y sabatina y para quienes vienen de hogares con baja escolaridad, con tutorías en horarios compatibles con el trabajo o el cuidado en casa, y acceso a internet y computador. Antes de ampliarlo, conviene comparar los resultados con grupos similares que no participen y no usar el modelo para clasificar o excluir estudiantes.]

## 🧠 Lo que aprendimos
[Como estudiantes de análisis de datos, aprendimos que antes de sacar conclusiones hay que limpiar la información y revisar cuántos registros tiene cada grupo, verificando la estructuración de los datos. También que una diferencia entre promedios no demuestra una causa, porque varios factores pueden ir juntos y las variables analizadas son múltiples.]

---
**Datos:** ver [`datos/README.md`](datos/README.md) para las fuentes y licencias.
