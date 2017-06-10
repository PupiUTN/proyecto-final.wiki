                                              Buenas Prácticas Generales 
Elemento                               Convención                                               Ejemplo
Paquetes               El prefijo del nombre de los paquetes debe respetar                package com.sun.eng;
                       la convención "Lower case" y debe ser uno de los            package com.apple.quicktime.v2;
                      nombres de dominio de alto nivel (com, edu, gov, net)                  org.wikipedia.
                       Los subsecuentes componentes del nombre del paquete varían 
                       de acuerdo a las convenciones de nombres internas de cada 
                       organización.

Clases e             Los nombres de las clases e interfaces deben ser sustantivos       public class ImageSprite{}
interfaces           y respetar la convención "Pascal case".                   
                    Evitar usar abreviaturas a no ser que la abreviatura sea mas 
                     conocida como URL o HTML

 
Métodos            El nombre de los métodos deben ser vervos y respetar                 public void drawImage() {}
                   la convención "Camel case"                                         public void fillPolygon() {}


Variables            El nombre de todas las variables debe respetar la                  int i;
                     convención "Camel case". Los nombres de variables no                char c;
                     deben empezar con guion bajo o el signo dolar.                    String gameTitle;
                     Los nombres de variables deben ser cortos pero 
                     significativos, se deben evitar nombres 
                     de un solo carácter, excepto para variables 
                    de índices temporales.Nombres comunes para variables
                    temporales son i, j, k, m, y n para enteros; 
                    c, d, y e para caracteres.

Constantes          El nombre de todas las constantes debe respetar la                  final float PI = 3.14;
                    convención "Upper case". En caso de existir mas de              final float WINDOW_SCALE = 2;
                   una palabra, estas serán separadas por un guion bajo.


