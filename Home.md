Ciclos de vida

componentDidUpdate: Peticiones al servidor, timeout...

componentWillUnmount: Cuando se actualiza las propiedades

componentWillUnmount: Por ejemplo para comprobar una tarea que esta en proceso, se utiliza mucho con un setinterva, cuando el componente desaparezca eliminar el evento. Se ejecuta antes de ocultarlo en el dom

Peticiones sin Librerias
fetch('https:').then(response => response.json()).then(a => console.log(JSON.stringify(a)))

Pintando listas
Obligatorio poner el key para identificar cual es eso es por el virtual dom

/** si el input tiene un name y se llame igual que la propiedad se puede hacer computando el estado [name]
this.setState({
    [name]: value 
  })


{...props} sirve para setear todas las props

let number = [1,1,1,1,2,3,5]
Array.from(New Set(number))
