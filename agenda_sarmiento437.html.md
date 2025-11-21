**agenda_sarmiento437.html**  
<!DOCTYPE html>  
<html lang="es">  
<head>  
<meta charset="UTF-8">  
<title>Agenda de Turnos - Peluquería</title>  
<style>  
  body {  
    font-family: Arial, sans-serif;  
    background: #f4f4f4;  
    padding: 30px;  
  }  
  .container {  
    max-width: 700px;  
    margin: auto;  
    background: white;  
    padding: 30px;  
    border-radius: 12px;  
    box-shadow: 0 0 12px rgba(0,0,0,0.1);  
  }  
  h1 {  
    text-align: center;  
    margin-bottom: 10px;  
  }  
  .info {  
    background: #eaf4ff;  
    padding: 15px;  
    border-left: 5px solid #409cff;  
    border-radius: 8px;  
    margin-bottom: 20px;  
  }  
  label {  
    font-weight: bold;  
    display: block;  
    margin-top: 15px;  
  }  
  input, textarea {  
    width: 100%;  
    padding: 10px;  
    margin-top: 5px;  
    border-radius: 8px;  
    border: 1px solid #ccc;  
  }  
  button {  
    margin-top: 20px;  
    width: 100%;  
    padding: 14px;  
    background: #007bff;  
    color: white;  
    border: none;  
    font-size: 16px;  
    border-radius: 8px;  
    cursor: pointer;  
  }  
  button:hover {  
    background: #005fcc;  
  }  
</style>  
</head>  
  
<body>  
<div class="container">  
  <h1>Reservá tu turno</h1>  
  
  <div class="info">  
    <p><strong>Dirección:</strong> Sarmiento 437</p>  
    <p><strong>Servicio:</strong> Corte normal — $8.000</p>  
    <p><strong>Duración:</strong> 30 minutos</p>  
    <p><strong>Días:</strong> Martes, Miércoles y Jueves</p>  
    <p><strong>Horario:</strong> 16:00 a 20:30</p>  
  </div>  
  
  <form id="form">  
    <label>Nombre completo</label>  
    <input id="name" required placeholder="Ej: Juan Pérez">  
  
    <label>Teléfono / WhatsApp</label>  
    <input id="phone" required placeholder="Ej: 11 2345 6789">  
  
    <label>Fecha</label>  
    <input id="date" type="date" required>  
  
    <label>Hora</label>  
    <input id="time" type="time" min="16:00" max="20:30" step="1800" required>  
  
    <label>Mensaje (opcional)</label>  
    <textarea id="msg" rows="3"></textarea>  
  
    <button type="submit">Enviar reserva</button>  
  </form>  
</div>  
  
<script>  
document.getElementById("form").addEventListener("submit", function(e){  
  e.preventDefault();  
  
  const name = encodeURIComponent(document.getElementById("name").value);  
  const phone = encodeURIComponent(document.getElementById("phone").value);  
  const date = encodeURIComponent(document.getElementById("date").value);  
  const time = encodeURIComponent(document.getElementById("time").value);  
  const msg = encodeURIComponent(document.getElementById("msg").value);  
  
  const email = "Bigogliojuancruz83@gmail.com";  
  
  const subject = encodeURIComponent("Nuevo turno solicitado por " + name);  
  
  const body =  
    "Nuevo turno solicitado:%0A%0A" +  
    "Nombre: " + name + "%0A" +  
    "Teléfono: " + phone + "%0A" +  
    "Fecha: " + date + "%0A" +  
    "Hora: " + time + "%0A" +  
    "Dirección: Sarmiento 437%0A%0A" +  
    "Mensaje: " + msg;  
  
  window.location.href = "mailto:" + email + "?subject=" + subject + "&body=" + body;  
});  
</script>  
  
</body>  
</html>  
