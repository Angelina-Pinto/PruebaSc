Sección 3 — Code Review: detecta los problemas 

3.1 Fragmento A — Cálculo de mora
Bug funcional, Aplicar en el valor diff valor absoluto para que el valor sea positivo
y al realizar la diferencia aunque la fecha de vencimiento sea mayor a la 
fecha actual el calculo de los dias no saldrá como negativo 

3.2 Fragmento B — Registro de pago
Bug funcional, La estructura de código para registrar pago se guarda en una variable 
lo cual se podría mejorar utilizando funciones 


3.3 Fragmento C — API de historial (React + Node) 
1.Bug funcional, Cuando se carga la página no tiene un pageload que permita que si en el historial 
el cliente no tiene creditos se muestre el contenido vacio también que deberia de 
cargarse la información en un gridview y no como un h1 

2.Bug Seguridad,  trabajar con token de acceso 

3. bueg de seguridad, las contraseñas no deberian de aparecer en los logs como recomedación 
evaluar de mejor manera el rendimiento del programdor "junior"

3.4 Fragmento D — Hook de React
Bug funcional, Implemente la logica de filtrado en un endpoint que consulte a la base de datos 

