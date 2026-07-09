# pedido-de-namoro
pedido de namoro impossível de recusar
<!DOCTYPE html>
<html lang= "en">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Queres namorar comigo?</title> 
    </head>

    <body>
        <div id="conteudo">
        <h2>Queres namorar comigo?</h2>
        <button onclick="Sim()">Sim</button>
        <button onmouseover="desvia(this)">Não</button>
        </div >
    </body>

    <style>
        #conteudo { 
            background-image: url(https://i.pinimg.com/736x/f1/c0/7d/f1c07d94084055c65a802fec3adca595.jpg);
            background-repeat: no-repeat;
            background-size: cover;
            background-position:center;
            min-height: 75vh;
            text-align: left;
            width: 100%; 
            padding: 150px 0 0 270px;
}
            h2 {
    color: #ffffff;   /* change the text color */
    font-size: 32px;
  }
        button {
            padding: 10px 20px;
            font-size: 15px;
            position: relative;
            transition: transform 0.2s ease, left 0.2s ease, top 0.2s ease;
  }
    </style>
<script>
    function Sim(){
        alert("Good boy");
    }
    function desvia(){
        console.log("Não cliques aqui!!")

    }
    function desvia(botao) {
    const x = Math.floor(Math.random() * 200) - 100;
    const y = Math.floor(Math.random() * 200) - 100;

    botao.style.position = "absolute";
    botao.style.left = `${Math.max(10, Math.min(80, 50 + x))}%`;
    botao.style.top = `${Math.max(10, Math.min(80, 50 + y))}%`;
    }
</script>
</html>
