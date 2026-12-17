# Conclusiones

Para empezar, cabe destacar que este proyecto exige un nivel importante e
integra la gran mayoría de los conocimientos vistos en clase; creemos que aporta
muchísimo para adquirir una lógica de programación distinta y aprender a pensar
bajo los paradigmas funcional y concurrente. Ya en la práctica, lo que más nos
sorprendió antes y después de medir fue el comportamiento al combinar el índice
invertido con el paralelismo: dábamos por hecho que, como el índice mejoraba
tanto los tiempos en la versión secuencial, al llevarlo a paralelo iba a volar.
Sin embargo, notamos que las ganancias no se acumulan; al quitar la mayoría de
las comparaciones, el peso se trasladó a las etapas que siguen corriendo en
serie, demostrándo por qué la Ley de Amdahl cuando hay partes que siguen siendo
secuenciales siempre hay un limite en el que el sistema puede mejorar

Si volviéramos a empezar, tal vez intentaríamos repartir las tareas en más
núcleos para no desaprovecharlos solo partiéndolas en dos, por ejemplo al armar
las huellas y el índice invertido. En esas partes nos quedamos cortos dividiendo
el trabajo en solo dos mitades, cuando pudimos haber hecho algo parecido a lo de
las similitudes: seguir repartiendo el trabajo en pedazos más pequeños hasta un
límite util.

En cuanto al limite, esta solución funciona bien para cientos o unos pocos miles
de documentos, pero con cientos de miles ya no aguanta: en la versión directa la
cantidad de parejas crece demasiado rapido, y en la versión con índice
terminariamos llenando la memoria RAM y atascados al quitar duplicados y ordenar.
Para pasar de ahi tocaría dejar de hacer comparaciones exactas y usar metodos
aproximados con resúmenes más livianos. Como pendiente, talvez la opcion de 
probar todo con textos reales y no solo de prueba, donde las oraciones 
o muletillas muy repetidas pueden cambiar bastante los resultados creemos que valdria
la pena probarlo.
