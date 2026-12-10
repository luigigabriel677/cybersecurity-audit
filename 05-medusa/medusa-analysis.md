# Análise de Autenticação SSH — Metasploitable 2

## 1. Objetivo

Documentar a análise de autenticação SSH em um ambiente de laboratório controlado, utilizando Kali Linux como máquina de auditoria e Metasploitable 2 como máquina de testes.

## 2. Ambiente utilizado

| Componente | Informação |
|---|---|
| Máquina de auditoria | Kali Linux |
| Máquina de testes | Metasploitable 2 |
| IP do Kali Linux | 192.168.56.102 |
| IP do Metasploitable 2 | 192.168.56.101 |
| Serviço analisado | SSH |
| Porta | TCP 22 |

## 3. Reconhecimento do serviço

Foi realizada uma verificação de serviços utilizando Nmap.

O resultado identificou o serviço SSH na porta TCP 22, executando OpenSSH 4.7p1.

O servidor utiliza algoritmos de chave antigos, incompatíveis com as configurações padrão de segurança do cliente SSH moderno.

## 4. Teste de autenticação

Durante a conexão inicial, foi identificada uma incompatibilidade entre os algoritmos de chave SSH.

Após habilitar temporariamente a compatibilidade com o algoritmo legado RSA para essa conexão, foi possível estabelecer a comunicação.

A autenticação foi realizada com a conta de treinamento disponibilizada pelo próprio ambiente Metasploitable 2.

**Resultado:** acesso SSH confirmado.

## 5. Validação do acesso

Após a autenticação, foram executados comandos de identificação:

- `whoami`: retornou `msfadmin`.
- `hostname`: retornou `metasploitable`.
- `pwd`: retornou `/home/msfadmin`.
- `ls -la`: permitiu visualizar os arquivos e diretórios da conta.

Também foi identificado o diretório `/home/msfadmin/vulnerable`, contendo aplicações de treinamento como Samba, MySQL SSL, TikiWiki e TWiki.

## 6. Análise de segurança

O teste demonstrou riscos associados a:

- Utilização de versões antigas de serviços.
- Compatibilidade com algoritmos criptográficos legados.
- Exposição de serviços de acesso remoto.
- Utilização de credenciais de treinamento conhecidas.

Uma conta com credenciais fracas ou padrão pode permitir acesso não autorizado quando o serviço está acessível.

## 7. Recomendações

- Atualizar o servidor SSH para uma versão suportada.
- Desabilitar algoritmos criptográficos obsoletos.
- Substituir credenciais padrão.
- Adotar senhas fortes e exclusivas.
- Restringir o acesso SSH por rede e firewall.
- Monitorar tentativas de autenticação.
- Avaliar a adoção de autenticação por chave pública.

## 8. Conclusão

O laboratório permitiu identificar serviços expostos e validar a autenticação SSH em uma máquina de treinamento.

O acesso foi confirmado e documentado com evidências obtidas diretamente no terminal.

Os resultados demonstram a importância de manter serviços atualizados, utilizar credenciais seguras e restringir o acesso remoto.
