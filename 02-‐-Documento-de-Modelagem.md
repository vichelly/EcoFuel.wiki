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

![Diagrama de caso de uso (8)](https://github.com/user-attachments/assets/79f64e8e-a8ee-470c-b358-c9c3437dac70)

| Identificação | UC-01 Comparação de Combustíveis |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário solicita ao aplicativo a melhor opção de combustível em termos de custo-benefício. O sistema realiza a busca dos postos próximos e compara os preços e dados obtidos via API, retornando a melhor alternativa para abastecimento.|
| *Atores* | Motorista/Empresas de Transporte e API|
| *Pré-Condição* | Possuir o aplicativo |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário requisita a melhor opção de combustível<br> 2. Usuário fornece sua localização atual <br>3. Aplicativo recebe localização do usuário<br> 4. O aplicativo requisita a API os postos mais próximos com base na localização do usuário.<br> 5. A API busca as informações disponíveis e retorna os dados ao aplicativo. <br>6. O aplicativo recebe os dados dos postos, incluindo preços e disponibilidade. <br> 7. É realizada a comparação dos preços dos combustíveis e outros critérios relevantes. <br>8. O melhor custo-benefício é calculado <br>9. O resultado é apresentado ao usuário.|
| *Fluxo Alternativo* | - |

| Identificação | UC-02 Gráfico de média histórica |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário solicita ao aplicativo a média dos preços de combustível dentro do período um ano |
| *Atores* | Motorista/Empresas de Transporte e API |
| *Pré-Condição* | Possuir o aplicativo |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário requisita uma histórico de média de preço dos combustíveis<br> 2. O aplicativo recebe a solicitação do cliente <br>3. O aplicativo requisita os dados históricos de preço do combustível para a API.<br> 4. A API processa a solicitação e busca as informações. <br>5. A API retorna os dados ao aplicativo. <br>6. O aplicativo cria um gráfico com as informações recebidas da API.<Br> 7. O aplicativo fornece ao cliente o gráfico solicitado |
| *Fluxo Alternativo* | - |

| Identificação | UC-01 Cadastro no sistema |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário que deseja utilizar outras funcionalidades do aplicativo precisa ter um login |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Possuir o aplicativo |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário acessa a pagina de cadastro<br> 2. O aplicativo solicita os dados do usuário (nome, e-mail e senha) <br> 3. O usuário fornece os dados solicitados. <br>4. O aplicativo salva os dados do usuário e cria uma conta nova. <br> 5. Usuário recebe acesso ao seu usuário e a outras funcionalidades do aplicativo |
| *Fluxo Alternativo* | - |
| *Fluxo Exceção* | 1. Os dados fornecidos pelo usuário são inválidos. <Br>2. Retorna ao passo 2 do Fluxo Principal |

| Identificação | UC-02 Realizar cadastro |
| ---------------- | ------------------------------ |
| *Descrição* | O usuário cria um cadastro no aplicativo. |
| *Atores* | Motorista/Empresas de Transporte |
| *Pré-Condição* | Usuário ter selecionado opção de cadastro |
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário acessa a pagina de cadastro<br> 2. Os aplicativo solicita os dados do usuário (nome, e-mail e senha) <br> 3. O usuário fornece os dados solicitados. <br>4. O aplicativo salva os dados do usuário e cria uma conta nova. <br> 5. Usuário recebe acesso ao seu usuário e a outras funcionalidades do aplicativo |
| *Fluxo Alternativo* | 1. O usuário já possui um cadastro <br>2. O usuário acessa a tela de login.<br> 3. O aplicativo solicita credenciais do usuário (e-mail e senha). <br>4. O usuário insere as informações e confirma o login.<br> 5. O sistema valida as credenciais. <br>6. O usuário obtém acesso ao sistema |
| *Fluxo Exceção* | 1p. Os dados fornecidos pelo usuário são inválidos. <Br>2p. Retorna ao passo 2 do Fluxo Principal <br> 1a. Os dados fornecidos pelo usuário são inválidos. <Br>2a. Retorna ao passo 4 do Fluxo Alternativo |

| Identificação | UC-04 Notificações|
| ---------------- | ------------------------------ |
| *Descrição* | O usuário realiza login no sistema para acessar as configurações de notificações do aplicativo. |
| *Atores* | Motorista/Empresas de Transporte e Plataformas de Notícias|
| *Pré-Condição* | Possuir um cadastro|
| *Pós-Condição* | - |
| *Fluxo Principal* | 1. O usuário faz login no sistema <Br>2. O usuário acessa a opção de notificações no aplicativo.<br> 3. O sistema exibe opções de personalização (exemplo: tipo de combustível, frequência de notificações).<br> 4. O usuário seleciona as configurações desejadas.<br> 5. O sistema salva as configurações do usuário.<br> 6. A plataforma de notícias detecta mudanças nos preços dos combustíveis.<br> 7. A informação é enviada para o aplicativo. <br>8. O sistema verifica quais usuários ativaram as notificações.<br> 9. O sistema prepara notificações personalizadas para os usuários com notificações <Br> 10. O aplicativo formata a noticia recebida e envia a notificação ao usuário <br>11. O usuário recebe a notificação via push/e-mail e pode visualizar a informação sobre mudanças nos preços dos combustíveis.|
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