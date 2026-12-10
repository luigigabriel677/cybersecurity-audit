# Análise de Acesso Anônimo SMB

## 1. Objetivo

Verificar se o serviço Samba permite identificar compartilhamentos sem autenticação por usuário e senha.

## 2. Ferramenta

smbclient — cliente SMB utilizado para interagir com compartilhamentos de rede.

## 3. Comando utilizado

`smbclient -L 192.168.56.101`

## 4. Resultado observado

O servidor permitiu login anônimo e apresentou os seguintes compartilhamentos:

- print$
- tmp
- opt
- IPC$
- ADMIN$

Servidor identificado como Samba 3.0.20-Debian.

## 5. Análise de segurança

A possibilidade de listar compartilhamentos anonimamente pode revelar informações sobre a estrutura de arquivos e recursos de um servidor.

Essa configuração deve ser avaliada para determinar se usuários não autenticados possuem permissões além da simples visualização da lista.

## 6. Recomendações

- Desabilitar acesso anônimo quando não for necessário.
- Exigir autenticação nos compartilhamentos.
- Revisar permissões de leitura e escrita.
- Restringir o acesso por rede.
- Atualizar versões antigas do Samba.

## 7. Conclusão

Foi confirmado que o servidor permite listar compartilhamentos SMB sem autenticação convencional. A descoberta demonstra a importância de revisar permissões e configurações de acesso anônimo.
