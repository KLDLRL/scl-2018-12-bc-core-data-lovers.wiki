Welcome to the scl-2018-12-bc-core-data-lovers wiki!

document.getElementById("cifra").addEventListener("click", ()=> { //cifra es el boton que ejecutara
    let textoingresado = document.getElementById("texto").value;//es el valor obtenido de lainformacion (en la formula)
    textoingresado = String(textoingresado);
    let offsetingresado = document.getElementById("offset").value;//es el otro valor obtenido (en la formula)
    offsetingresado = Number(offsetingresado);  
     document.getElementById("mensaje3").innerHTML = `${cipher.encode(textoingresado,offsetingresado)}`;
    son los dos valores obtenidos y chiper es la data
    document.getElementById("division1").style.display="none";//lo que se oculta
    document.getElementById("division2").style.display="block";//la caja que muetra la informacion
