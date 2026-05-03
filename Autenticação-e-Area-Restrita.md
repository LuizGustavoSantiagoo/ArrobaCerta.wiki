# Funcionalidades


# Explicação de Conceitos

### Definição de Autenticação
A autenticação é o processo de verificar e confirmar a identidade de um usuário, sistema ou dispositivo. Basicamente, é a etapa onde o sistema responde à pergunta: "Você é realmente quem diz ser?". Para provar essa identidade, o usuário geralmente apresenta credenciais, que podem ser classificadas em três fatores:
Algo que você sabe: Uma senha ou um PIN.
Algo que você tem: Um smartphone (para receber um código SMS) ou um token físico.
Algo que você é: Biometria, como impressão digital ou reconhecimento facial.

Referência Bibliográfica: PFLEEGER, Charles P.; PFLEEGER, Shari Lawrence; MARGULIES, Jonathan. Security in Computing. 5. ed. Prentice Hall, 2015.

###  Diferença entre Autenticação e Autorização
Esses dois conceitos são frequentemente confundidos, mas ocorrem em etapas diferentes da segurança de um sistema:
Autenticação (AuthN): Confirma a identidade do usuário. Exemplo: Fazer login com e-mail e senha para entrar no sistema do banco.
Autorização (AuthZ): Confirma as permissões do usuário. Responde à pergunta: "Agora que sei quem você é, o que você tem permissão para fazer?". Exemplo: Uma vez logado, você tem autorização para ver o seu próprio saldo, mas não tem autorização para ver o saldo de outro cliente ou alterar as taxas de juros do banco.

Referência Bibliográfica: MCDONALD, Malcolm. Web Security for Developers: Real Threats, Practical Defense. No Starch Press, 2020.

###  Funcionamento de Cookies e Sessões
A web utiliza o protocolo HTTP, que é stateless (sem estado). Isso significa que cada clique que você dá em um site é tratado como uma requisição isolada; o servidor não "lembra" de você da página anterior. Para resolver isso e manter um usuário logado, usamos sessões e cookies:
O usuário se autentica (envia login e senha).
O servidor valida as credenciais, cria uma Sessão (um espaço na memória ou banco de dados do servidor armazenando os dados desse usuário) e gera um identificador único (Session ID).
O servidor devolve esse Session ID para o navegador do usuário em formato de Cookie.
Nas próximas requisições, o navegador envia esse Cookie automaticamente. O servidor lê o Cookie, encontra a Sessão correspondente e reconhece que o usuário já está logado.

Referência Bibliográfica: GOURLEY, David; TOTTY, Brian; et al. HTTP: The Definitive Guide. O'Reilly Media, 2002.


### Cookies/Sessões vs. Outros Métodos (JWT, HTTP Authentication)
Existem diferentes arquiteturas para lidar com a autenticação:
Cookies/Sessões (Stateful): Como explicado acima, o servidor precisa armazenar o estado da sessão.
Vantagem: É fácil cancelar o acesso de alguém imediatamente (basta apagar a sessão no servidor).
Desvantagem: Consome memória no servidor e é mais difícil de escalar em sistemas com múltiplos servidores.
JWT - JSON Web Tokens (Stateless): Após o login, o servidor gera um token assinado criptograficamente contendo os dados do usuário (payload) e envia ao cliente. O cliente o envia (geralmente no cabeçalho da requisição) toda vez que tentar acessar algo. O servidor não guarda nada na memória; ele apenas verifica se a assinatura do token é válida.
Vantagem: Excelente para APIs e sistemas escaláveis, pois o servidor não precisa armazenar estado.
Desvantagem: É complexo invalidar um token antes que ele expire naturalmente (se um token for roubado, o invasor pode usá-lo até a data de validade expirar).
HTTP Authentication (Basic/Digest): É o método nativo mais antigo do HTTP, onde as credenciais (usuário:senha) são codificadas (em Base64) e enviadas no cabeçalho de cada requisição. Hoje em dia é raramente usado para usuários finais em aplicações modernas, sendo restrito a sistemas legados ou comunicação interna de APIs simples.

Referência Bibliográfica: MADDEN, Neil. API Security in Action. Manning Publications, 2020.


###  O Papel do Middleware na Autenticação
Na arquitetura de desenvolvimento web, um middleware é um software que atua como um intermediário no fluxo de uma requisição. No contexto da segurança, o middleware atua como um "porteiro". Antes de deixar o usuário acessar uma página ou dado protegido (como /painel-de-controle), a requisição passa pelo middleware de autenticação. Ele intercepta o pedido e faz o seguinte:
Verifica se existe um token JWT ou um Cookie válido na requisição.
Se for válido, ele "abre a porta" e permite que o sistema continue processando o pedido do usuário.
Se for inválido ou ausente, ele "fecha a porta" imediatamente, rejeita a requisição e retorna uma mensagem de erro (geralmente o código HTTP 401 Unauthorized), impedindo acessos indevidos sem que o restante do código do sistema precise se preocupar com isso.

Referência Bibliográfica: BROWN, Ethan. Web Development with Node and Express: Leveraging the JavaScript Stack. 2. ed. O'Reilly Media, 2019.


# Pull Request