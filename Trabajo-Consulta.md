# Programación Funcional y Reactiva 
## Trabajo de consulta Higher Order Functions 
### Objetivos:
- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro.
### Descripción:
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese 
método estable lo siguiente:

![image](https://github.com/jaramirez37/TrabajoConsultaProgramacionFuncional/assets/73543524/070f7db1-993d-4799-8eb2-b5e9c970aaf7)

En donde:

![image](https://github.com/jaramirez37/TrabajoConsultaProgramacionFuncional/assets/73543524/88066d9b-2d50-4cb3-be84-c2c82bb20a0e)

Un ejemplo de aproximación es el siguiente:

![image](https://github.com/jaramirez37/TrabajoConsultaProgramacionFuncional/assets/73543524/947fb6d1-f332-4c8f-bbcb-617324d59309)

Utilizando los conceptos expuestos anteriormente debe: 
1. Crear una función con nombre (integracion) que use el método de Simpson para 
calcular el valor aproximado de cualquier función . Se recomienda analizar lo 
siguiente:

     1. El tipo de dato que devolverá la función integracion 
        **La funcion de integracion devolvera un dato de tipo Double**
     2. ¿Cuáles son los parámetros que recibe la función? 
        **La funcion recibe como parametros, otra funcion que recibe un Double y retorna un Double y tambien recibe a y b de valor Double, y estos seran **
        **los limites de la funcion de integracion.**
2. Aproxima el valor de las siguientes integrales definidas usando la función 
integracion creada en el paso 1.

![image](https://github.com/jaramirez37/TrabajoConsultaProgramacionFuncional/assets/73543524/96920c0a-9320-4ee8-b0ef-8766ad5b8308)

3. Calcula el error que se presenta en cada aproximación. El error es igual al valor 
absoluto de la resta entre el valor esperado y el valor obtenido, así:

![image](https://github.com/jaramirez37/TrabajoConsultaProgramacionFuncional/assets/73543524/74f92bd1-6149-4412-aa64-d1209b48ea40)

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.