# Correas de cubierta con perfiles Acesco

Aplicación web académica para diseñar correas de cubierta en perfil C de lámina formada en frío con el catálogo de perfiles PHR Grado 50 de Acesco. El usuario ingresa la geometría y las cargas de la cubierta; la aplicación arma las combinaciones de carga, revisa los 35 perfiles del catálogo por resistencia y deflexión, recomienda el más liviano que cumple y genera la memoria de cálculo.

Curso Construcción y Diseño Estructural II (17146), Facultad de Arquitectura, Universidad del Atlántico.

* Aplicación: https://cristiand794640.github.io/correas-acesco/
* Instructivo con ejemplo resuelto: https://cristiand794640.github.io/correas-acesco/instructivo.html

La aplicación funciona en el navegador, sin instalación. También puede descargarse `index.html` y abrirse localmente.

## Normas y datos

* NSR-10 Título B: combinaciones de carga (B.2.4.2), carga viva de cubierta (Tabla B.4.2.1-2), granizo (B.4.8.3) y presión mínima de viento (B.6.1.3.2).
* NSR-10 Título F, capítulo F.4, método de diseño con coeficientes de carga y resistencia (DCCR).
* Catálogo Acesco perfiles PHR Grado 50: Manual técnico Perfiles C y Z Grado 50 (Tabla 14) y Ficha técnica de perfiles, actualización No. 12 (marzo de 2025).
* Fy = 345 MPa.
* Límites de deflexión de referencia: IBC, Tabla 1604.3.

## Limitaciones conocidas

* Solo correas de luz simple (simplemente apoyadas); no calcula correas continuas.
* El número de templetes (0, 1 o 2) se usa para la longitud sin arriostrar y la flexión en el eje débil; la aplicación no diseña los templetes.
* La rigidez rotacional de la cubierta kφ es 0 por defecto, porque Acesco no publica un valor; con kφ = 0 el pandeo distorsional es conservador.
* No revisa arrugamiento del alma en apoyos, perforaciones del alma, conexiones, templetes ni anclajes de la cubierta.
* Las presiones de viento las calcula el usuario con NSR-10 B.6.

Herramienta académica e independiente; no es el software oficial de Acesco (Arquimet). El usuario es responsable de verificar sus resultados, y la herramienta no reemplaza el diseño firmado por un ingeniero civil con matrícula profesional.
