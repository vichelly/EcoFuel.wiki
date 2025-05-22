## Esquema de Mensagens

> **Esquema de mensagem para serviço de Posto**<br><Br>
![image](https://github.com/user-attachments/assets/f3e5f968-db0f-49d7-83e1-27ff89f313ae)<br>

> **Esquema de mensagem para serviço de Preço**<br><Br>
![image](https://github.com/user-attachments/assets/ed6b0ce3-5358-4bea-8806-51f7f65f5d94)

> **Esquema de mensagem para serviço de Usuário**<br><Br>
![image](https://github.com/user-attachments/assets/451aa193-84cd-4d06-84e3-7927ff352059)

> **Esquema de mensagem para serviço de Notificação**<br><Br>
![image](https://github.com/user-attachments/assets/e9af20e4-0798-41d2-8be6-14f45ea0e41d)

## Interface

> **Interface Serviço Posto**<br><br>
![image](https://github.com/user-attachments/assets/86d66cde-9ca7-4d24-9493-a43f2347a2a3)

> **Interface Serviço Preço**<br><br>
![image](https://github.com/user-attachments/assets/2fd8d15c-f75f-47bf-bf19-6b5a416ab1d6)

> **Interface Serviço Usuário**<br><br>
![image](https://github.com/user-attachments/assets/91e895d5-1829-4bb7-b0a2-3fc774e12913)

> **Interface Serviço Notificação**<br><br>
![image](https://github.com/user-attachments/assets/a8825545-73b6-46e8-b777-bd23e0d16cb8)

## Politicas

> Serviço Posto

Autenticação | Não exige autenticação.
-- | --
Autorização | Poderá ser acessado por usuários da aplicação.
Criptografia | Será utilizado TLS como algoritmo de criptografia para o tráfego de dados.
Limites de uso | Não possui limites de uso.

> Serviço Preço

Autenticação | Não exige autenticação.
-- | --
Autorização | Poderá ser acessado por usuários da aplicação.
Criptografia | Será utilizado TLS como algoritmo de criptografia para o tráfego de dados.
Limites de uso | Não possui limites de uso.

> Serviço Usuário

Autenticação | Será utilizado o sistema de autenticação da própria plataforma..
-- | --
Autorização | Poderá ser acessado por usuários da aplicação.
Criptografia | Será utilizado RSA com SHA-256.
Limites de uso | 1000 por minuto.

> Serviço Notificação

Autenticação | Será utilizado o sistema de autenticação da própria plataforma..
-- | --
Autorização | Poderá ser acessado por usuários da aplicação.
Criptografia | Será utilizado TLS.
Limites de uso | Enviar notificações de mudança de preço: 10.000 por minuto.

## SLA's 

> Serviço Posto

Disponibilidade | O serviço deve estar disponível 99,5% do tempo por mês, o que equivale a um tempo máximo de indisponibilidade permitido de aproximadamente 36 horas por mês.
-- | --
Tempo de resposta | Tempo máximo de resposta para cada requisição: 2 segundos
Taxa de sucesso | O serviço deve garantir uma taxa de sucesso de pelo menos 99,5% para todas as requisições válidas.
Capacidade de processamento | Deve suportar até 1000 requisições por segundo.
Suporte Técnico | **Horário de atendimento:** Segunda a sexta, das 08:00 às 18:00 (horário local) <br>**Tempo máximo de resposta:** <br> - Incidentes críticos (serviço inoperante): em até 15 minutos <br> - Problemas de desempenho: em até 1 hora <br> - Dúvidas técnicas gerais: em até 1 dia útil <br> **Canal de atendimento:** E-mail e plataforma de chamados

> Serviço Preço

Disponibilidade | O serviço deve estar disponível 99,5% do tempo por mês, o que equivale a um tempo máximo de indisponibilidade permitido de  aproximadamente 36 horas por mês.
-- | --
Tempo de resposta | Tempo máximo de resposta para cada requisição: 2 segundos
Taxa de sucesso | O serviço deve garantir uma taxa de sucesso de pelo menos 99,5% para todas as requisições válidas.
Capacidade de processamento | Deve suportar até 1000 requisições por segundo.
Suporte Técnico | **Horário de atendimento:** Segunda a sexta, das 08:00 às 18:00 (horário local) <br>**Tempo máximo de resposta:** <br> - Incidentes críticos (serviço inoperante): em até 15 minutos <br> - Problemas de desempenho: em até 1 hora <br> - Dúvidas técnicas gerais: em até 1 dia útil <br> **Canal de atendimento:** E-mail e plataforma de chamados

> Serviço Usuário

Disponibilidade | O serviço deve estar disponível 99% do tempo por mês, o que equivale a um tempo máximo de indisponibilidade permitido de  aproximadamente 72 horas por mês.
-- | --
Tempo de resposta | Tempo Médio de resposta de 300 ms; 95% das requisições respondidas em até 500 ms 
Taxa de sucesso | O serviço deve garantir uma taxa de sucesso de pelo menos 99% para todas as requisições válidas.
Capacidade de processamento | Deve suportar até 400 requisições por segundo.
Suporte Técnico | **Horário de atendimento:** Segunda a sexta, das 08:00 às 18:00 (horário local) <br>**Tempo máximo de resposta:** <br> - Incidentes críticos (serviço inoperante): em até 15 minutos <br> - Problemas de desempenho: em até 1 hora <br> - Dúvidas técnicas gerais: em até 1 dia útil <br> **Canal de atendimento:** E-mail e plataforma de chamados

> Serviço Notificação

Disponibilidade | O serviço deve estar disponível 99% do tempo por mês, o que equivale a um tempo máximo de indisponibilidade permitido de  aproximadamente 72 horas por mês.
-- | --
Tempo de resposta | Tempo Médio de resposta de 300 ms; 95% das requisições respondidas em até 500 ms 
Taxa de sucesso | O serviço deve garantir uma taxa de sucesso de pelo menos 99% para todas as requisições válidas.
Capacidade de processamento | Deve suportar até 400 requisições por segundo.
Suporte Técnico | **Horário de atendimento:** Segunda a sexta, das 08:00 às 18:00 (horário local) <br>**Tempo máximo de resposta:** <br> - Incidentes críticos (serviço inoperante): em até 15 minutos <br> - Problemas de desempenho: em até 1 hora <br> - Dúvidas técnicas gerais: em até 1 dia útil <br> **Canal de atendimento:** E-mail e plataforma de chamados

## Diagramas de Realização de Serviço

> Serviço Posto

![image](https://github.com/user-attachments/assets/b8f03a6c-8e39-4812-9e0a-9af80e515418)

> Serviço Preço

![image](https://github.com/user-attachments/assets/e490be38-4df9-46c8-91eb-3c4c97b1c44e)

> Serviço Usuário

![image](https://github.com/user-attachments/assets/16618e4c-e0e8-4000-b4ae-542069facf74)

> Serviço Notificação

![image](https://github.com/user-attachments/assets/dc0a3204-aa05-48a4-ab93-50a4222f84e4)








