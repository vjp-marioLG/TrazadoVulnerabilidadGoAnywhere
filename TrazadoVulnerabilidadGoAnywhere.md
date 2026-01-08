## Trazado

Vamos a realizar el seguimiento de una vulnerabilidad tomando como referencia [este aviso publicado por el INCIBE](https://www.incibe.es/empresas/avisos/autodesk-ha-publicado-multiples-vulnerabilidades-que-afectan-autocad).

En dicho aviso se informa de la existencia de varias vulnerabilidades que afectan a la aplicación `AutoCAD`, desarrollada por Autodesk.

Como en este artículo no se proporciona el identificador concreto de las vulnerabilidades, accedemos al apartado de referencias, donde se incluyen enlaces a los comunicados publicados por el propio fabricante:

![](img/1.png)

Al acceder al [enlace situado en la parte inferior de la página](https://www.autodesk.com/trust/security-advisories/adsk-sa-2023-0018) somos redirigidos a la página oficial de Autodesk, donde se describen en detalle las vulnerabilidades detectadas.

## Información sobre Vulnerabilidades

En esta sección se muestra una descripción general de los problemas identificados, pudiendo comprobar que se trata de varias vulnerabilidades distintas.

Además, el desarrollador informa sobre los productos y versiones afectados, así como los enlaces desde los que es posible descargar los parches de seguridad o versiones del software donde las vulnerabilidades ya han sido corregidas.

![](img/2.png)

A continuación, vamos a realizar el trazado de la primera vulnerabilidad listada, que en este caso corresponde a la __CVE-2023-29073__.

Para obtener información sobre esta vulnerabilidad podemos recurrir, al menos, a dos fuentes oficiales:

- [El registro CVE mantenido por cve.org](https://www.cve.org/CVERecord?id=CVE-2023-29073)
- [La Base de Datos Nacional de Vulnerabilidades (NVD) del NIST](https://nvd.nist.gov/vuln/detail/CVE-2023-29073)

## Información sobre el riesgo o criticidad de una vulnerabilidad

Desde la [entrada correspondiente en la NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-29073), lo primero que se muestra es la valoración de la criticidad de la vulnerabilidad, junto con el vector CVSS utilizado para su cálculo.

En este caso, la vulnerabilidad obtiene una puntuación de 9.8, por lo que se clasifica como __crítica__.

![](img/3.png)

Al situar el cursor sobre el vector CVSS, se muestran los valores de las distintas métricas que se han utilizado para calcular dicha puntuación.

![](img/4.png)

## Información sobre las debilidades explotadas

Otra información relevante es identificar las debilidades que están siendo explotadas. Esta información puede obtenerse tanto desde la NVD como desde CVE.org.

![](img/5.png)

En este caso se observa que la vulnerabilidad explota dos debilidades: **CWE-787** y **CWE-122**. A continuación, se analiza cada una de ellas.

- **CWE-787**

> [Información disponible en cwe.mitre.org](https://cwe.mitre.org/data/definitions/787.html)
>
> En esta página se pueden seleccionar distintas vistas. Si se elige la vista __Complete__, se muestra toda la información disponible.
>
> ![](img/6.png)
>
> Esta debilidad consiste en la escritura fuera de los límites de la memoria asignada, lo que puede permitir la modificación de datos de control, direcciones de retorno o incluso la ejecución de código.
>
> Entre las mitigaciones propuestas se encuentra el uso de lenguajes que reduzcan o eviten este tipo de errores.
>
> También se indican medidas a aplicar durante las fases de diseño y arquitectura, como el uso de librerías y métodos seguros.
>
> Se puede observar que esta debilidad es común en lenguajes como C y C++, lo que sugiere que la aplicación podría estar desarrollada en alguno de ellos.
>
> ![](img/7.png)
>
> Finalmente, se muestran las relaciones con otras debilidades. CWE-787 deriva de la CWE-119 y es debilidad padre de la CWE-121 y la CWE-122, siendo esta última la segunda debilidad asociada a la vulnerabilidad analizada.
>
> ![](img/8.png)

- **CWE-122**

> [Información disponible en cwe.mitre.org](https://cwe.mitre.org/data/definitions/122.html)
>
> Esta debilidad corresponde a un desbordamiento de pila (*heap-based buffer overflow*) y se considera una variante de la debilidad anterior, de la cual es hija.
>
> También se indica que es frecuente en aplicaciones desarrolladas en C y C++. En esta página se muestra la relación con distintos patrones de ataque.
>
> ![](img/9.png)
>
> El patrón de ataque asociado es **CAPEC-92**.

## Información sobre patrones de ataque

La información sobre los patrones de ataque puede consultarse en la base de datos mantenida por MITRE en [capec.mitre.org](https://capec.mitre.org/).

En este caso, se ha determinado que la vulnerabilidad puede explotarse mediante el [patrón de ataque CAPEC-92](https://capec.mitre.org/data/definitions/92.html).

Al igual que en las páginas de CWE, se puede seleccionar la vista `Complete` para acceder a toda la información disponible.

> Este patrón de ataque se denomina `desbordamiento de enteros` y consiste en forzar a una variable a tomar valores fuera del rango permitido, provocando un comportamiento inesperado.
>
> ![](img/10.png)
>
> Se describe el flujo de ejecución del ataque, los requisitos previos, las habilidades necesarias y las posibles consecuencias sobre la integridad, confidencialidad y disponibilidad.
>
> ![](img/11.png)

## Descarga del Registro CVE de la vulnerabilidad

El `CVE Record` es un registro que contiene información estructurada sobre una vulnerabilidad concreta.

Este registro se utiliza para el tratamiento automatizado de la información y puede ser consumido por distintas herramientas de seguridad.

Incluye información en formatos como XML o JSON relacionada con CWE, CPE, CAPEC, entre otros.

Se puede acceder a este registro desde la página de cve.org mediante la opción __View JSON__.

![](img/12.png)

En algunos casos, el registro CVE incluye información adicional que no se muestra directamente en la vista web.

> ![](img/13.png)

