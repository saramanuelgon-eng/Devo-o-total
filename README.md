<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Caminho da Fé - Guiando Jovens Cristãos Angolanos</title>
    <style>
        :root {
            --primary: #CE1126; /* Vermelho da bandeira de Angola */
            --secondary: #000000; /* Preto da bandeira */
            --accent: #FFC72C; /* Amarelo da bandeira */
            --light: #f8f9fa;
            --dark: #343a40;
            --success: #28a745;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f5f5;
            color: var(--dark);
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* Header */
        header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-right: 10px;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 1.5rem;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: var(--accent);
        }
        
        .auth-buttons button {
            background: white;
            color: var(--primary);
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .auth-buttons button:hover {
            background: var(--accent);
            color: white;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(206, 17, 38, 0.8), rgba(0, 0, 0, 0.9)), url('https://images.unsplash.com/photo-1534237710431-e2fc698436d0?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 5rem 0;
            text-align: center;
        }
        
        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
        }
        
        .cta-button {
            background: var(--accent);
            color: var(--secondary);
            border: none;
            padding: 0.8rem 2rem;
            font-size: 1.1rem;
            border-radius: 30px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .cta-button:hover {
            background: white;
            color: var(--primary);
        }
        
        /* Features Section */
        .features {
            padding: 4rem 0;
            background: white;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: var(--primary);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .feature-card {
            background: var(--light);
            border-radius: 8px;
            padding: 2rem;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }
        
        .feature-card:hover {
            transform: translateY(-5px);
        }
        
        .feature-icon {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }
        
        .feature-card h3 {
            margin-bottom: 1rem;
            color: var(--primary);
        }
        
        /* Pro Version */
        .pro-version {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 4rem 0;
            text-align: center;
        }
        
        .pro-version h2 {
            margin-bottom: 1rem;
        }
        
        .pro-features {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 2rem;
            margin: 2rem 0;
        }
        
        .pro-feature {
            background: rgba(255,255,255,0.1);
            padding: 1.5rem;
            border-radius: 8px;
            width: 200px;
        }
        
        .pro-button {
            background: var(--accent);
            color: var(--secondary);
            border: none;
            padding: 0.8rem 2rem;
            font-size: 1.1rem;
            border-radius: 30px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .pro-button:hover {
            background: white;
            color: var(--primary);
        }
        
        /* Contact Section */
        .contact {
            padding: 4rem 0;
            background: white;
        }
        
        .contact-info {
            text-align: center;
            margin-top: 2rem;
        }
        
        .contact-item {
            margin: 1rem 0;
            font-size: 1.1rem;
        }
        
        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            padding: 2rem 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .social-links {
            margin: 1rem 0;
        }
        
        .social-links a {
            color: white;
            margin: 0 10px;
            font-size: 1.5rem;
        }
        
        /* Modal de Política de Privacidade */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
            z-index: 1000;
            overflow: auto;
        }
        
        .modal-content {
            background-color: white;
            margin: 5% auto;
            padding: 2rem;
            width: 80%;
            max-width: 800px;
            border-radius: 8px;
            position: relative;
        }
        
        .close-button {
            position: absolute;
            top: 1rem;
            right: 1.5rem;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--primary);
        }
        
        /* Preços em Kz */
        .pricing {
            background: var(--light);
            padding: 4rem 0;
            text-align: center;
        }
        
        .pricing-cards {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 2rem;
            margin-top: 2rem;
        }
        
        .pricing-card {
            background: white;
            border-radius: 8px;
            padding: 2rem;
            width: 300px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .pricing-card.pro {
            border: 2px solid var(--accent);
            transform: scale(1.05);
        }
        
        .price {
            font-size: 2rem;
            font-weight: bold;
            color: var(--primary);
            margin: 1rem 0;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
            }
            
            nav ul {
                margin: 1rem 0;
            }
            
            .hero h1 {
                font-size: 2rem;
            }
            
            .pro-features, .pricing-cards {
                flex-direction: column;
                align-items: center;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas cross">✝</i>
                    <span>Caminho da Fé</span>
                </div>
                <nav>
                    <ul>
                        <li><a href="#features">Funcionalidades</a></li>
                        <li><a href="#pro">Versão Pro</a></li>
                        <li><a href="#pricing">Preços</a></li>
                        <li><a href="#contact">Contato</a></li>
                        <li><a href="#" id="privacy-link">Política de Privacidade</a></li>
                    </ul>
                </nav>
                <div class="auth-buttons">
                    <button>Entrar</button>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>Guiando Jovens Angolanos no Caminho da Fé</h1>
            <p>Um aplicativo cristão moderno feito em Angola para conectar jovens com Deus através de desafios, devocionais, diário espiritual e playlists de adoração.</p>
            <button class="cta-button">Comece Agora Gratuitamente</button>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <h2 class="section-title">Funcionalidades Principais</h2>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-tasks"></i>
                    </div>
                    <h3>Desafios Diários</h3>
                    <p>Desafios espirituais adaptados para jovens angolanos, inspirados nos algoritmos modernos para manter o engajamento.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-calendar-alt"></i>
                    </div>
                    <h3>Jejuns Programados</h3>
                    <p>Planos de jejum com acompanhamento espiritual e suporte da comunidade angolana.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-clock"></i>
                    </div>
                    <h3>Horários de Devocional</h3>
                    <p>Lembretes e sugestões de horários para seu momento com Deus, personalizados para a rotina angolana.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-book"></i>
                    </div>
                    <h3>Diário Espiritual</h3>
                    <p>Escreva seus pensamentos e receba versículos bíblicos relacionados como resposta.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-music"></i>
                    </div>
                    <h3>Playlists Espirituais</h3>
                    <p>Músicas cristãs angolanas e internacionais organizadas por situação espiritual.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-globe-africa"></i>
                    </div>
                    <h3>Feito em Angola</h3>
                    <p>Conteúdo culturalmente relevante para jovens angolanos, com expansão para todos os países lusófonos.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Pro Version -->
    <section class="pro-version" id="pro">
        <div class="container">
            <h2>Versão Pro - Experiência Completa</h2>
            <p>Desbloqueie recursos exclusivos para aprofundar sua jornada espiritual</p>
            <div class="pro-features">
                <div class="pro-feature">
                    <h3>Planos Avançados</h3>
                    <p>Estudos bíblicos detalhados e planos de leitura personalizados</p>
                </div>
                <div class="pro-feature">
                    <h3>Mentoria</h3>
                    <p>Acesso a mentores espirituais angolanos para orientação individual</p>
                </div>
                <div class="pro-feature">
                    <h3>Conteúdo Exclusivo</h3>
                    <p>Vídeos, podcasts e artigos de líderes cristãos angolanos renomados</p>
                </div>
                <div class="pro-feature">
                    <h3>Comunidade Premium</h3>
                    <p>Grupos exclusivos de discussão e apoio mútuo com jovens angolanos</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Pricing Section -->
    <section class="pricing" id="pricing">
        <div class="container">
            <h2 class="section-title">Planos e Preços</h2>
            <div class="pricing-cards">
                <div class="pricing-card">
                    <h3>Versão Gratuita</h3>
                    <div class="price">0 Kz</div>
                    <ul style="text-align: left; margin: 1rem 0;">
                        <li>Desafios diários básicos</li>
                        <li>Devocionais semanais</li>
                        <li>Diário espiritual</li>
                        <li>Playlists limitadas</li>
                    </ul>
                    <button class="cta-button">Começar Agora</button>
                </div>
                <div class="pricing-card pro">
                    <h3>Versão Pro</h3>
                    <div class="price">2.500 Kz/mês</div>
                    <ul style="text-align: left; margin: 1rem 0;">
                        <li>Todos os recursos gratuitos</li>
                        <li>Conteúdo exclusivo angolano</li>
                        <li>Mentoria espiritual</li>
                        <li>Comunidade premium</li>
                        <li>Playlists ilimitadas</li>
                        <li>Suporte prioritário</li>
                    </ul>
                    <button class="pro-button">Experimente Grátis por 7 Dias</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <h2 class="section-title">Entre em Contato</h2>
            <div class="contact-info">
                <div class="contact-item">
                    <i class="fas fa-phone"></i>
                    <span>Telefone: +244 932 566 050 (Angola)</span>
                </div>
                <div class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <span>Email: saramanuelgon@gmail.com</span>
                </div>
                <div class="contact-item">
                    <i class="fas fa-map-marker-alt"></i>
                    <span>Desenvolvido em Angola, para todo o mundo lusófono</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="logo">
                    <i class="fas cross">✝</i>
                    <span>Caminho da Fé</span>
                </div>
                <p>Guiando jovens cristãos angolanos e de todos os países lusófonos</p>
                <div class="social-links">
                    <a href="#"><i class="fab fa-facebook"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-tiktok"></i></a>
                    <a href="#"><i class="fab fa-youtube"></i></a>
                </div>
                <p>&copy; 2023 Caminho da Fé. Todos os direitos reservados. <a href="#" id="footer-privacy-link" style="color: var(--accent);">Política de Privacidade</a></p>
            </div>
        </div>
    </footer>

    <!-- Modal de Política de Privacidade -->
    <div id="privacy-modal" class="modal">
        <div class="modal-content">
            <span class="close-button">&times;</span>
            <h2>Política de Privacidade</h2>
            <p><strong>Última atualização:</strong> 15 de Novembro de 2023</p>
            
            <h3>1. Informações que Coletamos</h3>
            <p>Coletamos informações que você nos fornece diretamente, incluindo:</p>
            <ul>
                <li>Informações de cadastro (nome, email, idade)</li>
                <li>Conteúdo do diário espiritual (opcional)</li>
                <li>Preferências de devocionais e desafios</li>
                <li>Dados de uso do aplicativo</li>
            </ul>
            
            <h3>2. Como Usamos Suas Informações</h3>
            <p>Utilizamos suas informações para:</p>
            <ul>
                <li>Personalizar sua experiência espiritual</li>
                <li>Enviar versículos bíblicos relacionados ao seu diário</li>
                <li>Melhorar nossos serviços</li>
                <li>Enviar notificações sobre novos desafios e conteúdo</li>
            </ul>
            
            <h3>3. Compartilhamento de Informações</h3>
            <p>Não vendemos ou alugamos suas informações pessoais. Podemos compartilhar informações apenas:</p>
            <ul>
                <li>Com seu consentimento explícito</li>
                <li>Para cumprir obrigações legais</li>
                <li>Com prestadores de serviços que nos ajudam a operar o aplicativo</li>
            </ul>
            
            <h3>4. Seus Direitos</h3>
            <p>Você tem o direito de:</p>
            <ul>
                <li>Acessar e corrigir seus dados pessoais</li>
                <li>Solicitar a exclusão de sua conta</li>
                <li>Optar por não receber comunicações</li>
                <li>Exportar seus dados do diário espiritual</li>
            </ul>
            
            <h3>5. Segurança</h3>
            <p>Implementamos medidas de segurança para proteger suas informações, especialmente o conteúdo sensível do seu diário espiritual.</p>
            
            <h3>6. Contato</h3>
            <p>Para questões sobre esta política de privacidade, entre em contato:</p>
            <p>Email: saramanuelgon@gmail.com<br>
            Telefone: +244 932 566 050</p>
            
            <p><em>Esta política aplica-se a usuários de todos os países lusófonos, com respeito às legislações locais de proteção de dados.</em></p>
        </div>
    </div>

    <script>
        // Simulação de funcionalidades básicas
        document.addEventListener('DOMContentLoaded', function() {
            // Botão CTA
            const ctaButton = document.querySelector('.cta-button');
            ctaButton.addEventListener('click', function() {
                alert('Em breve: Cadastro disponível! Enquanto isso, entre em contato conosco.');
            });
            
            // Botão Pro
            const proButton = document.querySelector('.pro-button');
            proButton.addEventListener('click', function() {
                alert('Versão Pro - Experimente gratuitamente por 7 dias! Entre em contato para ativar seu trial.');
            });
            
            // Navegação suave
            document.querySelectorAll('nav a').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    if(this.getAttribute('href').startsWith('#')) {
                        e.preventDefault();
                        const targetId = this.getAttribute('href');
                        document.querySelector(targetId).scrollIntoView({
                            behavior: 'smooth'
                        });
                    }
                });
            });
            
            // Modal de Política de Privacidade
            const privacyModal = document.getElementById('privacy-modal');
            const privacyLink = document.getElementById('privacy-link');
            const footerPrivacyLink = document.getElementById('footer-privacy-link');
            const closeButton = document.querySelector('.close-button');
            
            privacyLink.addEventListener('click', function(e) {
                e.preventDefault();
                privacyModal.style.display = 'block';
            });
            
            footerPrivacyLink.addEventListener('click', function(e) {
                e.preventDefault();
                privacyModal.style.display = 'block';
            });
            
            closeButton.addEventListener('click', function() {
                privacyModal.style.display = 'none';
            });
            
            window.addEventListener('click', function(e) {
                if (e.target === privacyModal) {
                    privacyModal.style.display = 'none';
                }
            });
        });
    </script>
</body>
</html>
