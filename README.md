<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Distribuidora - Categorias</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .bg-inicial {
            background-image: url('https://images.unsplash.com/photo-1534438327276-14e5300c3a48?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            position: relative;
        }
        .bg-inicial::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            z-index: 1;
        }
        .content {
            position: relative;
            z-index: 2;
        }
        .bg-academia {
            background-image: url('https://images.unsplash.com/photo-1517836357463-d25dfeac3438?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            position: relative;
        }
        .bg-academia::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.7);
            z-index: 1;
        }
    </style>
</head>
<body class="font-sans">

    <!-- PÁGINA INICIAL -->
    <div id="paginaInicial" class="bg-inicial min-h-screen">
        <div class="content max-w-6xl mx-auto px-4 py-12">
            <header class="text-center mb-12">
                <h1 class="text-5xl font-bold text-white mb-4">Bem-vindo</h1>
                <p class="text-xl text-gray-200">Escolha a categoria</p>
            </header>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
                <div onclick="abrirCategoria('landerlan')" class="cursor-pointer group text-center p-6 rounded-2xl transition-all duration-300 hover:bg-white/10">
                    <div class="w-24 h-24 mx-auto mb-4 bg-blue-600 text-white rounded-full flex items-center justify-center text-4xl shadow-lg group-hover:scale-110 transition-transform">
                        <i class="fas fa-dumbbell"></i>
                    </div>
                    <h3 class="text-3xl font-bold text-white drop-shadow-lg">Landerlan</h3>
                </div>
                <div onclick="abrirCategoria('neopharma')" class="cursor-pointer group text-center p-6 rounded-2xl transition-all duration-300 hover:bg-white/10">
                    <div class="w-24 h-24 mx-auto mb-4 bg-green-600 text-white rounded-full flex items-center justify-center text-4xl shadow-lg group-hover:scale-110 transition-transform">
                        <i class="fas fa-pills"></i>
                    </div>
                    <h3 class="text-3xl font-bold text-white drop-shadow-lg">Neopharma</h3>
                </div>
                <div onclick="abrirCategoria('max')" class="cursor-pointer group text-center p-6 rounded-2xl transition-all duration-300 hover:bg-white/10">
                    <div class="w-24 h-24 mx-auto mb-4 bg-purple-600 text-white rounded-full flex items-center justify-center text-4xl shadow-lg group-hover:scale-110 transition-transform">
                        <i class="fas fa-fire-alt"></i>
                    </div>
                    <h3 class="text-3xl font-bold text-white drop-shadow-lg">Max</h3>
                </div>
            </div>
        </div>
    </div>

    <!-- PÁGINA LANDERLAN -->
    <div id="paginaLanderlan" class="hidden bg-academia min-h-screen">
        <div class="content max-w-6xl mx-auto px-4 py-12">
            <div class="flex justify-between items-center mb-8">
                <h1 class="text-4xl font-bold text-white">Landerlan</h1>
                <button onclick="voltar()" class="bg-white text-blue-600 px-6 py-2 rounded-lg font-bold hover:bg-gray-100">
                    <i class="fas fa-arrow-left mr-2"></i> Voltar
                </button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <div class="bg-white rounded-xl shadow-lg p-6 text-center cursor-pointer" onclick="abrirProduto('Whey Protein Premium', 'Proteína de alta absorção', 129.90, 'https://images.unsplash.com/photo-1593081691571-98980a010aed?w=300&h=300&fit=crop', 'blue')">
                    <img src="https://images.unsplash.com/photo-1593081691571-98980a010aed?w=300&h=300&fit=crop" alt="Produto" class="mx-auto mb-4 rounded-lg h-48 object-cover">
                    <h4 class="font-bold text-lg">Whey Protein Premium</h4>
                    <p class="text-gray-600 text-sm">Proteína de alta absorção</p>
                    <p class="text-green-600 font-bold text-xl mt-2">R$ 129,90</p>
                    <button class="mt-3 bg-blue-600 text-white px-4 py-2 rounded-lg w-full">Comprar</button>
                </div>
                <div class="bg-white rounded-xl shadow-lg p-6 text-center cursor-pointer" onclick="abrirProduto('Creatina Monohidratada', 'Força e performance', 89.90, 'https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=300&h=300&fit=crop', 'blue')">
                    <img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=300&h=300&fit=crop" alt="Produto" class="mx-auto mb-4 rounded-lg h-48 object-cover">
                    <h4 class="font-bold text-lg">Creatina Monohidratada</h4>
                    <p class="text-gray-600 text-sm">Força e performance</p>
                    <p class="text-green-600 font-bold text-xl mt-2">R$ 89,90</p>
                    <button class="mt-3 bg-blue-600 text-white px-4 py-2 rounded-lg w-full">Comprar</button>
                </div>
                <div class="bg-white rounded-xl shadow-lg p-6 text-center cursor-pointer" onclick="abrirProduto('BCAA 2:1:1', 'Recuperação muscular', 75.00, 'https://images.unsplash.com/photo-1626399118738-01e5e808838d?w=300&h=300&fit=crop', 'blue')">
                    <img src="https://images.unsplash.com/photo-1626399118738-01e5e808838d?w=300&h=300&fit=crop" alt="Produto" class="mx-auto mb-4 rounded-lg h-48 object-cover">
                    <h4 class="font-bold text-lg">BCAA 2:1:1</h4>
                    <p class="text-gray-600 text-sm">Recuperação muscular</p>
                    <p class="text-green-600 font-bold text-xl mt-2">R$ 75,00</p>
                    <button class="mt-3 bg-blue-600 text-white px-4 py-2 rounded-lg w-full">Comprar</button>
                </div>
            </div>
        </div>
    </div>

    <!-- PÁGINA NEOPHARMA -->
    <div id="paginaNeopharma" class="hidden bg-academia min-h-screen">
        <div class="content max-w-6xl mx-auto px-4 py-12">
            <div class="flex justify-between items-center mb-8">
                <h1 class="text-4xl font-bold text-white">Neopharma</h1>
                <button onclick="voltar()" class="bg-white text-green-600 px-6 py-2 rounded-lg font-bold hover:bg-gray-100">
                    <i class="fas fa-arrow-left mr-2"></i> Voltar
                </button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <div class="bg-white rounded-xl shadow-lg p-6 text-center cursor-pointer" onclick="abrirProduto('Multivitamínico Full', 'Saúde e energia diária', 45.90, 'https://images.unsplash.com/photo-1556909114-f6e7ad7d3136?w=300&h=300&fit=crop', 'green')">
                    <img src="https://images.unsplash.com/photo-1556909114-f6e7ad7d3136?w=300&h=300&fit=crop" alt="Produto" class="mx-auto mb-4 rounded-lg h-48 object-cover">
                    <h4 class="font-bold text-lg">Multivitamínico Full</h4>
                    <p class="text-gray-600 text-sm">Saúde e energia diária</p>
                    <p class="text-green-600 font-bold text-xl mt-2">R$ 45,90</p>
                    <button class="mt-3 bg-green-600 text-white px-4 py-2 rounded-lg w-full">Comprar</button>
                </div>
                <div class="bg-white rounded-xl shadow-lg p-6 text-center cursor-pointer" onclick="abrirProduto('Ômega 3 Premium', 'Saúde cardiovascular', 68.00, 'https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?w=300&h=300&fit=crop', 'green')">
                    <img src="https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?w=300&h=300&fit=crop" alt="Produto" class="mx-auto mb-4 rounded-lg h-48 object-cover">
                    <h4 class="font-bold text-lg">Ômega 3 Premium</h4>
                    <p class="text-gray-600 text-sm">Saúde cardiovascular</p>
                    <p class="text-green-600 font-bold text-xl mt-2">R$ 68,00</p>
                    <button class="mt-3 bg-green-600 text-white px-4 py-2 rounded-lg w-full">Comprar</button>
                </div>
                <div class="bg-white rounded-xl shadow-lg p-6 text-center cursor-pointer" onclick="abrirProduto('Vitamina D3', 'Imunidade e ossos', 32.50, 'https://images.unsplash.com/photo-1543339308-43e59d6b73a6?w=300&h=300&fit=crop', 'green')">
                    <img src="https://images.unsplash.com/photo-1543339308-43e59d6b73a6?w=300&h=300&fit=crop" alt="Produto" class="mx-auto mb-4 rounded-lg h-48 object-cover">
                    <h4 class="font-bold text-lg">Vitamina D3</h4>
                    <p class="text-gray-600 text-sm">Imunidade e ossos</p>
                    <p class="text-green-600 font-bold text-xl mt-2">R$ 32,50</p>
                    <button class="mt-3 bg-green-600 text-white px-4 py-2 rounded-lg w-full">Comprar</button>
                </div>
            </div>
        </div>
    </div>

    <!-- PÁGINA MAX -->
    <div id="paginaMax" class="hidden bg-academia min-h-screen">
        <div class="content max-w-6xl mx-auto px-4 py-12">
            <div class="flex justify-between items-center mb-8">
                <h1 class="text-4xl font-bold text-white">Max</h1>
                <button onclick="voltar()" class="bg-white text-purple-600 px-6 py-2 rounded-lg font-bold hover:bg-gray-100">
                    <i class="fas fa-arrow-left mr-2"></i> Voltar
                </button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                
                <!-- PRODUTO DECA -->
                <div class="bg-white rounded-xl shadow-lg p-6 text-center cursor-pointer" onclick="abrirProduto('Deca', 'Aumento de massa muscular, força e recuperação rápida', 180.00, 'https://i.imgur.com/YZ5XmZb.jpg', 'purple')">
                    <img src="https://i.imgur.com/YZ5XmZb.jpg" alt="Deca" class="mx-auto mb-4 rounded-lg h-48 object-cover">
                    <h4 class="font-bold text-lg">Deca</h4>
                    <p class="text-gray-600 text-sm">Aumento de massa, força e recuperação</p>
                    <p class="text-green-600 font-bold text-xl mt-2">R$ 180,00</p>
                    <button class="mt-3 bg-purple-600 text-white px-4 py-2 rounded-lg w-full">Comprar</button>
                </div>

                <div class="bg-white rounded-xl shadow-lg p-6 text-center cursor-pointer" onclick="abrirProduto('Hipercalórico Massa', 'Ganho de peso rápido', 98.90, 'https://images.unsplash.com/photo-1593081691571-98980a010aed?w=300&h=300&fit=crop', 'purple')">
                    <img src="https://images.unsplash.com/photo-1593081691571-98980a010aed?w=300&h=300&fit=crop" alt="Produto" class="mx-auto mb-4 rounded-lg h-48 object-cover">
                    <h4 class="font-bold text-lg">Hipercalórico Massa</h4>
                    <p class="text-gray-600 text-sm">
