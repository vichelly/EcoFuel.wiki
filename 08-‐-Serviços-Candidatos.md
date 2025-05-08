## Operações Candidatas

Operação Candidata | Modelo To Be | Casos de Uso
-- | -- | --
Buscar Informações de postos por localização | API: Obtém informações dos postos | Implícito em UC-02: Buscar dados de postos próximos
Calcular melhor custo beneficio entre postos | APP: Realiza comparações com os dados da API | Necessário para UC-01 Requisita Custo-Benefício / UC-03 Visualizar
Buscar histórico de preços combustível | API: Obtém informações dos preços... | Implícito em UC-02: Enviar dados dos preços
Gerar gráfico histórico de preços | APP: Realiza a criação do gráfico | Necessário para UC-03 Visualizar gráfico
Autenticar Usuário | APP: Requisita verificação no sistema | UC-03 Realizar Login
Cadastrar novo usuário | APP: Recebe confirmação de cadastro | UC-02 Realizar cadastro
Atualizar preferencias de notificação | APP: Configurações de notificações do usuário | UC-02 Solicitar notificações
Enviar notificação de mudança de preço | Implícito na ação "Email/push para usuários..." | Implícito na execução de UC-03 Envia notificação
Coletar dados de cadastro | Implícito antes de "Recebe confirmação de cadastro" | Implícito na interação de UC-02 Realizar cadastro
Coletar credenciais de login | Implícito antes de "Requisita verificação no sistema" | Implícito na interação de UC-03 Realizar Login

## Serviços Candidatos

![Classe UML (1)](https://github.com/user-attachments/assets/de5daf62-aad2-48c6-97ac-e97260c7bb86)

## Camada de Serviços

![Classe UML (2)](https://github.com/user-attachments/assets/c2cdc9c0-c65a-4d87-a19b-3a183aca6a5b)

## Análise de Gaps

Serviço candidato | Operação candidata | Cenário de reuso
-- | -- | --
Posto | Buscar informações de postos por localização | Reuso direto das informações geográficas dos postos
Preços | Calcular melhor custo beneficio entre postos | Reuso da lógica de cálculo de custo-benefício
Preços | Buscar histórico de preços combustível | Reuso de dados históricos para contextualizar a comparação
Preços | Gerar gráfico histórico de preços | Implementar a geração de gráficos
Notificações | Cadastrar novo usuário | Implementar cadastro de usuário
Notificações | Coletar credenciais de login | Implementar coleta de credenciais
Notificações | Enviar notificação de mudança de preço | Implementar envio de push/email
Notificações | Atualizar preferencias de notificação | Implementar envio de notificações de mudança de preço conforme preferências



