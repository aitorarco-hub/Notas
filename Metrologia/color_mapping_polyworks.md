# COLOR MAPPING EN POLYWORKS

## PASOS

+ EQUIPO DE EJEMPLO: Arm Romer Absolute 7525SI 

1. Conectas el brazo con escaner al PC.  2. Desde el software RDS Control Panel
puedes cambiar la exposición del escáner. Por regla general: a mayor claridad
de la pieza, menor número de exposición.

![color_01](../Imagenes/color_01.png)

3. Abrimos PolyWorks y creamos un proyecto nuevo.  4. Le damos al botón de scan
y empezamos a realizar el escaneo. Dejaremos las opciones por defecto.  5. Si
la pieza se mueve o necesitamos realizar una posición adicional para
completarla: detendremos el escaneo, completaremos mallado y le daremos a
"Mover dispositivo > Personalizado".  6. A continuación haremos un nuevo
escaneo. Es importante escanear zonas de referencia para luego poder alinear
los dos escaneos.  7. Una vez tomados los dos escaneos los alinearemos como
"Mejor ajuste de datos a objeto de datos". Hay que entender como tal, un
escaneo es un objeto de datos.

![color_02](../Imagenes/color_02.png)

Te dará dos opciones, o alinear automáticamente o por pareja de puntos. Si la
pieza es un poco compleja o la has movido demasiado, mejor realizar pareja de
puntos.

![color_03](../Imagenes/color_03.png)

![color_04](../Imagenes/color_04.png)

Toma parejas de puntos, en las mismas zonas en un escaneo y en otro. Si le das
a la barra espaciadora podrás mover libremente la pieza. Al darle de nuevo,
puedes volver a dar puntos. Para finalizar botón secundario.

![color_05](../Imagenes/color_05.png)

Examina los resultados, si esta por debajo de la milésima es correcto, pero no
te fies solo de eso, observa la pieza y mira detenidamente que no haya algo
fuera de sitio. Si lo ves bien, cierra esa ventana.  8. Si al finalizar el
escaneo quedan "pieles" sobrantes, como las producidas por los soportes de
pieza, puedes hacer uso de la herramienta de selección con la barra
espaciadora. 

![color_06](../Imagenes/color_06.png)

Selecciona y borra con suprimir. Puedes hacer más grande el pincel con la rueda
del ratón. En la barra de la izquierda puedes seleccionar doble piel o piel
simple.  9. Ahora vamos a fusionar los escaneos creando un nuevo objeto de
datos.

![color_07](../Imagenes/color_07.png)

Seleccionamos la opción: "Fusionar modelos poligonales".  Esto nos creará una
malla que fusionará todos los escaneos. 

10. Ahora para realizar el mapa de color debemos poder comparar esta malla con
algo, por ejemplo, como suele ocurrir, con un CAD. Importamos el CAD:

![color_08](../Imagenes/color_08.png)

11. Ahora vamos a alinear nuestra malla con: "Mejor ajuste de datos a objeto de
referencia" siendo el .stp (CAD) nuestro objeto de referencia. 

![color_11](../Imagenes/color_11.png)


![color_12](../Imagenes/color_12.png)

12. Una vez alineado el cad con la malla podemos realizar el mapa de color: 

![color_13](../Imagenes/color_13.png)

Objeto de referencia: CAD Objeto de datos: Malla

![color_14](../Imagenes/color_14.png)

13. Establecer regla: Podemos modificar los valores min/max de la regla de la
derecha (los desvios).

![color_15](../Imagenes/color_15.png)

14. Una vez hecho el mapa de color la idea es situar la pieza "recta" haciendo
uso del dado que hay en la esquina inferior izquierda y tomar capturas. Una
captura por cada uno de los 6 lados. Lo optimo es empezar rotando hacia arriba,
hacer 4 rotaciones, regresar al origen y luego perfil izquierdo y perfil
derecho, asi cumpliriamos con los 6 lados. 

Las capturas se toman con el icono de la cámara de la barra superior y se
almacenan en la pestaña "editor de informe".

15. También podemos colocar banderines con datos allá donde queramos. 

![color_17](../Imagenes/color_17.png)

16. Una vez tenemos todas las capturas, las exportamos desde la pestaña:
"Editor de informes". Las necesitaremos para el informe (se hacen en Excel).

![color_18](../Imagenes/color_18.png)






