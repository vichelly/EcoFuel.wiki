## Objetivo
Este documento tem como objetivo mostrar nossa solução de software orientado a serviços,
mais precisamente sua modelagem.

## Modelo de Processo As Is
![image](https://github.com/user-attachments/assets/3a3a0469-b062-4cdc-b7db-a7a1bbbf4355)

## Modelo To Be

1.	Comparação de combustíveis<br><br>
![Combusta](https://github.com/user-attachments/assets/f157a234-a9a6-4ef2-8b98-3a67b91cd160)<br><br>

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Requisita combustível com melhor custo benefício |
| *Dados de entrada* | Localização atual |
| *Detalhamento do passo a passo da tarefa* | Ao entrar no app capturamos a localização do usuário |
| *Dados de Saída* | Dados da comparação  |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Requisita busca de dados dos postos disponiveis |
| *Dados de entrada* | Localização do user |
| *Detalhamento do passo a passo da tarefa* | Envia localização de user a API |
| *Dados de Saída* | Localização do user  |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Obtem informações de postos proximos |
| *Dados de entrada* | Localização do user |
| *Detalhamento do passo a passo da tarefa* | API recebe os dados de localização e busca em seus dados os postos mais próximos |
| *Dados de Saída* | Dados de postos próximos |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Realiza comparações com os dados da API |
| *Dados de entrada* | Dados da API |
| *Detalhamento do passo a passo da tarefa* | Com base nos dados processa as informações e retorna a comparação de preços de combustível ao user |
| *Dados de Saída* | Envia dados de comparação |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Dirige-se ao posto escolhido baseado nos dados recebidos |
| *Dados de entrada* | Dados da comparação |
| *Detalhamento do passo a passo da tarefa* | O usuário vai ao posto após sua decisão |
| *Dados de Saída* | N/A |

2.	Gráfico de média histórica<br><br>
![Graficao](https://github.com/user-attachments/assets/620065a7-36e7-499f-820c-1e925dffa55a)<br><br>

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Requisita gráfico com média histórica combustível |
| *Dados de entrada* | Requisição do user para visualizar os gráficos |
| *Detalhamento do passo a passo da tarefa* | O usuário quer ver o gráfico histórico do preço do combustível |
| *Dados de Saída* | Retorna gráfico ao user  |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Requisita busca de preços de combustível no período de 1 ano |
| *Dados de entrada* | Data atual |
| *Detalhamento do passo a passo da tarefa* | Requisita busca de preços de combustível no período de 1 ano para a API |
| *Dados de Saída* | Dados obtidos pela API |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Obtém informação dos preços dentro do período de 1 ano |
| *Dados de entrada* | Dados obtidos pela API |
| *Detalhamento do passo a passo da tarefa* | A API busca preços de combustível no período de 1 ano em sua base de dados |
| *Dados de Saída* | Dados |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Realiza criação do gráfico |
| *Dados de entrada* | Dados obtidos pela API |
| *Detalhamento do passo a passo da tarefa* | App recebe os dados e utiliza a lib de criação de gráficos para fazer um gráfico histórico por preço de combustível |
| *Dados de Saída* | Gráfico histórico |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Analisa variação de preço do combustível |
| *Dados de entrada* | Gráfico completo |
| *Detalhamento do passo a passo da tarefa* | O usuário consegue visualizar o gráfico que queria  |
| *Dados de Saída* | Gráfico histórico |

3.	Cadastro/Login no sistema<br><br>
![Cadastrao](https://github.com/user-attachments/assets/b798548f-c7c1-4250-83c1-b0a9c046d71b)<br><br>

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Solicita entrada no sistema |
| *Dados de entrada* | Email e senha |
| *Detalhamento do passo a passo da tarefa* | O usuário quer entrar no sistema ou se registrar |
| *Dados de Saída* | Novo registro ou login |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Requisita verificação no sistema |
| *Dados de entrada* | Email e senha |
| *Detalhamento do passo a passo da tarefa* | O app envia uma requisição ao banco de dados para verificar se o usuário possui registro, se tiver envia para tela do usuário se não terá que realizar o cadastro |
| *Dados de Saída* | Resposta de cadastrado ou não  |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Fornece dados para o cadastro |
| *Dados de entrada* | Email e senha |
| *Detalhamento do passo a passo da tarefa* | O app envia uma requisição ao sistema para verificar se user já existe |
| *Dados de Saída* | Novo registro ou login |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Realiza cadastro |
| *Dados de entrada* | Nome, Email e senha |
| *Detalhamento do passo a passo da tarefa* | Salva o novo usuário no sistema |
| *Dados de Saída* | Aviso de cadastro bem sucedido |

4.	Notificações<br><br>
![Diagrama em branco](https://github.com/user-attachments/assets/737b5d51-1379-448a-915b-a8780a6af4c7)
<br><br>

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Usuário já cadastrado solicita notificações de mudança de preço |
| *Dados de entrada* | Solicitação |
| *Detalhamento do passo a passo da tarefa* | Solicitação de notificação ou por push no app ou por e-mail  |
| *Dados de Saída* | Configurações salvas |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Usuário já cadastrado solicita notificações de mudança de preço |
| *Dados de entrada* | Solicitação |
| *Detalhamento do passo a passo da tarefa* | Solicitação de notificação ou por push no app ou por e-mail |
| *Dados de Saída* | Aviso |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Salva configuração de notificação do usuário |
| *Dados de entrada* | Solicitação |
| *Detalhamento do passo a passo da tarefa* | O app pega as solicitações e aplica em seu sistema de preferencias |
| *Dados de Saída* | Configuração salva |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Novidade na mudança de preço dos combustíveis |
| *Dados de entrada* | Nova notícia |
| *Detalhamento do passo a passo da tarefa* | A plataforma de notícias envia mudança de preço de combustível |
| *Dados de Saída* | Notícia |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Prepara e-mail/push para usuários com notificação ligada |
| *Dados de entrada* | Notícia |
| *Detalhamento do passo a passo da tarefa* | O app recebe a notícia e envia para usuário por meio de push ou e-mail |
| *Dados de Saída* | Email ou push para usuário |

| | |
| ---------------- | ------------------------------ |
| *Nome da Tarefa* | Recebe e-mail/push informando mudanças no preço dos combustíveis |
| *Dados de entrada* | Email ou push |
| *Detalhamento do passo a passo da tarefa* | O usuário recebe push em seu celular ou e-mail do app com a notícia de mudança de preço do combustível |
| *Dados de Saída* | N/A |

## Diagrama de Casos de uso

1.	Comparação de combustíveis<br><br>
![Diagrama de caso de uso](https://github.com/user-attachments/assets/b4ed1811-5fbe-4fe4-a9a0-bcc78a2d72c6)<br><br>

| Identificação | UC-01 Requisita combustível Melhor Custo-Benefício |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário solicita ao aplicativo a melhor opção de combustível em termos de custo-benefício. O sistema realiza a busca dos postos próximos e compara os preços e dados obtidos via API, retornando a melhor alternativa para abastecimento.|
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Possuir o aplicativo |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário requisita a melhor opção de combustível<br> 2. Usuário fornece sua localização atual <br>3. Aplicativo recebe localização e armazena |
| *Fluxo Alternativo* | - |

| Identificação | UC-02 Buscar dados de postos próximos |
| ---------------- | ------------------------------ |
| *Descrição* | A API fornece ao aplicativo os dados sobre os postos de combustíveis disponíveis na região do usuário. |
| *Atores* | API |
| *Pré-Condição* | Cliente ter fornecido localização |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O aplicativo requisita os postos mais próximos com base na localização do usuário.<br> 2. A API busca as informações disponíveis e retorna os dados ao aplicativo. <br>3. O aplicativo recebe os dados dos postos, incluindo preços e disponibilidade. |
| *Fluxo Alternativo* | - |

| Identificação | UC-03 Visualizar comparação de dados |
| ---------------- | ------------------------------ |
| *Descrição* | O aplicativo compara os dados dos postos retornados pela API
para indicar a melhor opção ao usuário |
| *Atores* | Motoristas/Empresas de Transporte |
| *Pré-Condição* | Cliente ter fornecido localização |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O aplicativo recebe os dados dos postos mais próximos<br> 2. É realizada a comparação dos preços dos combustíveis e outros critérios relevantes. <br>3. O melhor custo-benefício é calculado <br>4. O resultado é apresentado ao usuário. |
| *Fluxo Alternativo* | - |

2.	Gráfico de média histórica<br><br>
![Diagrama de caso de uso (1)](https://github.com/user-attachments/assets/90e32c45-b1b1-48d3-8c27-e96d847ed67c)<br><br>

| Identificação | UC-01 Requisita histórico de preço |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário solicita ao aplicativo a média dos preços de combustível dentro do período um ano |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Possuir o aplicativo |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário acessa a funcionalidade de busca média de preço de combustível<br> 2. O aplicativo recebe a solicitação do cliente |
| *Fluxo Alternativo* | - |

| Identificação | UC-02 Enviar dados dos preços |
| ---------------- | ------------------------------ |
| *Descrição* | O aplicativo solicita à API informações sobre os preços do combustível ao longo do tempo. |
| *Atores* | API |
| *Pré-Condição* | Usuário ter acessado a aba de média de preços de combustível |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O aplicativo requisita os dados históricos de preço do combustível para a API.<br> 2. A API processa a solicitação e busca as informações. <br>3. A API retorna os dados ao aplicativo. <br>4. O aplicativo cria um gráfico com as informações recebidas da API |
| *Fluxo Alternativo* | - |

| Identificação | UC-03 Visualizar gráfico |
| ---------------- | ------------------------------ |
| *Descrição* | O cliente visualiza o gráfico de histórico de preços |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Usuário ter acessado a aba de média de preços de combustível |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O aplicativo mostra ao cliente o gráfico criado<br> 2. O usuário visualiza o gráfico |
| *Fluxo Alternativo* | - |

3.	Cadastro/Login no sistema<br><br>
![Diagrama de caso de uso (6)](https://github.com/user-attachments/assets/192b384f-60b5-4656-affc-68c930649c69)<br><br>

| Identificação | UC-01 Requisitar acesso ao sistema |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário que deseja utilizar outras funcionalidades do aplicativo precisa ter um login |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Possuir o aplicativo |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário acessa a tela de cadastro/login.<br> 2. O usuário escolhe a opção de realizar cadastro ou login. |
| *Fluxo Alternativo* | - |

| Identificação | UC-02 Realizar cadastro |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário cria um cadastro no aplicativo. |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Usuário ter selecionado opção de cadastro |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário acessa a pagina de cadastro<br> 2. Os aplicativo solicita os dados do usuário (nome, e-mail e senha) <br> 3. O usuário fornece os dados solicitados. <br>4. O aplicativo salva os dados do usuário e cria uma conta nova. <br> 5. Usuário recebe acesso ao seu usuário e a outras funcionalidades do aplicativo |
| *Fluxo Exceção* | 1. Os dados fornecidos pelo usuário são inválidos. <Br>2. Retorna ao passo 2 do Fluxo Principal |

| Identificação | UC-03 Realizar login |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário já possui um cadastro no aplicativo e quer acessa-lo |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Usuário ter selecionado opção de login |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário acessa a pagina de login<br> 2. Os aplicativo solicita as credenciais do usuário (e-mail e senha) <br> 3. O usuário fornece os dados solicitados. <br>4. O aplicativo confirma os dados do usuário. <br> 5. Usuário recebe acesso ao seu usuário e a outras funcionalidades do aplicativo |
| *Fluxo Exceção* | 1. Os dados fornecidos pelo usuário são inválidos. <Br>2. Retorna ao passo 2 do Fluxo Principal |

4.	Notificações<br><br>
![Diagrama de caso de uso (7)](https://github.com/user-attachments/assets/198efc83-5678-4ed6-95f7-69f05d832cb2)<br><br>

| Identificação | UC-01 Realizar Login |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário realiza login no sistema para acessar as funcionalidades do aplicativo. |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Possuir o aplicativo |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário acessa a tela de login.<br> 2. O aplicativo solicita credenciais do usuário (e-mail e senha). 3. O usuário insere as informações e confirma o login.<br> 4. O sistema valida as credenciais. <br>5. O usuário obtém acesso ao sistema |
| *Fluxo Alternativo* | - |

| Identificação | UC-02 Solicitar Notificações |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário pode ativar notificações para ser informado sobre mudanças nos preços dos combustíveis. |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Possuir cadastro no aplicativo |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário acessa a opção de notificações no aplicativo.<br> 2. O sistema exibe opções de personalização (exemplo: tipo de combustível, frequência de notificações).<br> 3. O usuário seleciona as configurações desejadas.<br> 4.	O sistema salva as configurações do usuário. |
| *Fluxo Alternativo* | - |

| Identificação | UC-03 Enviar notificação de atualização  |
| ---------------- | ------------------------------ |
| *Descrição* | O aplicativo recebe atualizações de preços dos combustíveis e envia notificações para os usuários cadastrados. |
| *Atores* | Plataforma de Notícias |
| *Pré-Condição* | - |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. A plataforma de notícias detecta mudanças nos preços dos combustíveis.<br> 2.A informação é enviada para o aplicativo. <br>3. O sistema verifica quais usuários ativaram as notificações.<br> 4. O sistema prepara notificações personalizadas para os usuários com notificações |
| *Fluxo Alternativo* | - |

| Identificação | UC-04 Visualizar notificações |
| ---------------- | ------------------------------ |
| *Descrição* | O aplicativo envia notificações personalizadas para os usuários via push no celular ou e-mail. |
| *Atores* | Motoristas/Empresas de Transporte |
| *Pré-Condição* | Usuário ter ligados as notificações |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O aplicativo formata a noticia recebida e envia a notificação ao usuário <br>2. O usuário recebe a notificação via push/e-mail e pode visualizar a informação sobre mudanças nos preços dos combustíveis. |
| *Fluxo Alternativo* | - |

## Especificação das Regras de Negócio

Localização automática, comparação de preços<br>
Gráfico deve ter o período de 1 ano do preço<br>
Validação de dados, personalização de preferências<br>
Notícias por push ou e-mail<br>

## Especificação de Requisitos não funcionais

RNF01 - Obter dados de preços de combustíveis de fontes confiáveis (API externa ANP).<br>
RNF02 - A plataforma deve ser acessível via dispositivos móveis (Android/iOS).<br>
RNF03 – Bancos de dados para disponibilizar Histórico de Preços de Combustíveis da ANP