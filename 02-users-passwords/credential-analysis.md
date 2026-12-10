# Análise de Usuários e Senhas

## Objetivo
Avaliar os riscos associados ao uso de credenciais padrão, fracas ou previsíveis em ambientes computacionais.

## Ambiente
- Sistema de auditoria: Kali Linux
- Sistema de testes: Metasploitable 2
- Endereço IP: 192.168.56.101

## Evidência prática
Durante a análise do laboratório, foi identificada a conta de treinamento `msfadmin`.

A página inicial do Metasploitable 2 apresenta credenciais de acesso destinadas ao uso didático.

A autenticação SSH foi realizada com sucesso utilizando essa conta.

## Riscos identificados
- Utilização de credenciais padrão.
- Possibilidade de reutilização de senhas.
- Exposição de nomes de usuários.
- Ausência de políticas adequadas de autenticação.

## Recomendações
- Remover ou alterar credenciais padrão.
- Utilizar senhas fortes e exclusivas.
- Implementar autenticação multifator quando disponível.
- Monitorar tentativas de autenticação.
- Restringir serviços de acesso remoto.

## Resultado
A autenticação de treinamento foi confirmada no laboratório isolado. O teste demonstrou a importância de alterar credenciais padrão antes de disponibilizar um sistema em produção.


