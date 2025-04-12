## Estimativa de Complexidade

UCS | Tipo de interação | Regras de negócio | Entidades | Tipos de manipulação | Total de PNAs
-- | -- | -- | -- | -- | --
UC-01 - Comparação de combustíveis | Interface gráfica, Consulta a API ~ 1 + 3 | Localização automática, comparação de preços ~ 2 | 0 | Leitura de dados (ler), processamento(criar) ~ 2 | 8
UC-02 - Gráfico de média histórica | Interface, API ~ 2 | Gráfico deve ter o período de 1 ano do preço ~ 1 | 0 | Consulta a API(ler), renderizar  gráficos(criar) ~ 2 | 5
UC-03 - Cadastro / Login no sistema | Interface ~ 3 | Validação de dados, personalização de preferências ~ 2 | Usuário ~ 1 | Inserção no sistema (criar), atualização no perfil (atualizar) ~ 3 | 9
UC-04 - Notificações | API ~ 1 | Notícias por push ou e-mail ~ 1 | 0 | Envio de mensagem (criar) ~ 2 | 4

Coeficiente | PA | DA | PUC
-- | -- | -- | --
1 | 8 | 18 | 4
1 | 5 | 18 | 2,5
1 | 9 | 18 | 4,5
1 | 4 | 18 | 2

Total PUC = 13 

## Estimativa de Esforço, Prazo e Custos
1 PUC = 20h <br/>
3 TEAM MEMBERS = 24h de trabalho por dia <br/>
1 HORA = 70R$

UCS | Esforço | Prazo | Custo
-- | -- | -- | --
UC-01 | 80 | 3,3 | 5600
UC-02 | 50 | 2 | 3500
UC-03 | 90 | 3,75 | 6300
UC-04 | 40 | 1,6 | 2800


<br/>
Esforço Total = 260 horas
<br/>
Prazo Total = 10,65 + (10,65 * 0,2) = 12,78
<br/>
Custo Total = R$ 18.200




