<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha Loja Virtual</title>
    <style>
        /* Estilos Gerais (Aparência) */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f2f5;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 480px; /* Largura máxima estilo celular */
            background-color: #ffffff;
            padding: 40px 20px;
            text-align: center;
            box-shadow: 0 0 20px rgba(0,0,0,0.1);
        }

        /* Foto de Perfil e Título */
        .perfil img {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid #007bff;
            margin-bottom: 15px;
        }

        .perfil h1 {
            font-size: 22px;
            color: #333;
            margin-bottom: 5px;
        }

        .perfil p {
            color: #666;
            font-size: 14px;
            margin-bottom: 30px;
        }

        /* Área dos Links */
        .links {
            display: flex;
            flex-direction: column;
            gap: 15px; /* Espaço entre os botões */
        }

        /* Estilo dos Botões de Venda */
        .link-btn {
            display: block;
            background-color: #007bff;
            color: white;
            text-decoration: none;
            padding: 15px;
            border-radius: 8px;
            font-weight: bold;
            transition: transform 0.2s, background-color 0.2s;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        /* Efeito ao passar o mouse */
        .link-btn:hover {
            background-color: #0056b3;
            transform: translateY(-2px);
        }

        /* Estilo alternativo para botão secundário (WhatsApp, por exemplo) */
        .link-btn.whatsapp {
            background-color: #25D366;
        }
        .link-btn.whatsapp:hover {
            background-color: #128C7E;
        }

        /* Rodapé */
        footer {
            margin-top: 40px;
            font-size: 12px;
            color: #999;
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- Seção de Perfil -->
        <div class="perfil">
            <!-- Substitua o link abaixo pela URL da sua foto -->
            <img src="https://via.placeholder.com/150" alt="Logo ou Foto">
            <h1>Minha Loja</h1>
            <p>Os melhores produtos para você!</p>
        </div>

        <!-- Seção de Links (Aqui você adiciona suas vendas) -->
        <div class="links">
            
            <!-- Produto 1 -->
            <a href="https://www.google.com" class="link-btn" target="_blank">
                Ver Produto A
            </a>

            <!-- Produto 2 -->
            <a href="https://www.google.com" class="link-btn" target="_blank">
                Comprar Produto B
            </a>

            <!-- Link do WhatsApp (Opcional) -->
            <a href="https://wa.me/55SEUNUMERO" class="link-btn whatsapp" target="_blank">
                Fale no WhatsApp
            </a>

        </div>

        <footer>
            &copy; 2023 Minha Loja. Todos os direitos reservados.
        </footer>
    </div>

</body>
</html>
