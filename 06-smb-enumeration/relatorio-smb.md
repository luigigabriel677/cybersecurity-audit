'FIM_RELATORIO'
# Relatório de Análise SMB — Metasploitable 2

## 1. Objetivo

Realizar uma análise do serviço SMB disponível na máquina Metasploitable 2, identificando portas abertas, compartilhamentos disponíveis e possíveis permissões de acesso sem autenticação.

O objetivo foi avaliar a exposição do serviço e documentar os riscos encontrados durante a auditoria em laboratório controlado.

## 2. Ambiente utilizado

- Sistema de análise: Kali Linux
- Máquina alvo: Metasploitable 2
- IP da máquina Kali: 192.168.56.102
- IP da máquina alvo: 192.168.56.101
- Ambiente: máquinas virtuais no VirtualBox, em rede isolada.

## 3. Identificação das portas SMB

Foi utilizado o Nmap para verificar as portas TCP associadas ao serviço SMB.

Comando executado:

`nmap -sV -p 139,445 192.168.56.101`

Resultado observado:

| Porta | Estado | Serviço identificado |
|---|---|---|
| 139/TCP | Aberta | Samba / NetBIOS |
| 445/TCP | Aberta | Samba / SMB |

O serviço identificado foi Samba, com identificação de versão apresentada pelo Nmap como Samba smbd 3.X–4.X.

Essa descoberta confirmou que o serviço SMB estava ativo e acessível na máquina alvo.

## 4. Enumeração dos compartilhamentos

Foi utilizado o smbclient para listar os compartilhamentos disponíveis no servidor.

Comando executado:

`smbclient -L 192.168.56.101`

O servidor permitiu a listagem anônima dos seguintes compartilhamentos:

| Compartilhamento | Tipo |
|---|---|
| print$ | Disk |
| tmp | Disk |
| opt | Disk |
| IPC$ | IPC |
| ADMIN$ | IPC |

Durante a enumeração, também foi identificado o grupo de trabalho WORKGROUP.

O resultado demonstrou que era possível obter informações sobre os compartilhamentos sem fornecer credenciais convencionais.

## 5. Teste de acesso anônimo ao compartilhamento

Após identificar os compartilhamentos, foi realizado um teste de conexão anônima especificamente com o compartilhamento tmp.

Comando executado:

`smbclient //192.168.56.101/tmp -N`

O parâmetro `-N` foi utilizado para realizar a conexão sem solicitar senha.

Resultado observado:

`Anonymous login successful`

A conexão foi estabelecida com sucesso, permitindo interagir com o compartilhamento.

## 6. Teste de transferência de arquivo

Para verificar as permissões de escrita, foi criado um arquivo de teste na máquina Kali.

Comando utilizado:

`printf '%s\n' 'Teste de transferencia SMB - Auditoria Cybersecurity' > ~/arquivo-auditoria.txt`

Em seguida, o arquivo foi enviado ao compartilhamento remoto utilizando o comando `put` dentro do smbclient:

`put /home/kali/arquivo-auditoria.txt auditoria-lab.txt`

A transferência foi concluída com sucesso.

Posteriormente, foi utilizado o comando `ls auditoria-lab.txt` para confirmar a existência do arquivo no compartilhamento remoto.

O servidor confirmou a presença do arquivo com tamanho de 53 bytes.

**Resultado:** foi comprovada a possibilidade de escrita anônima no compartilhamento `tmp`.

## 7. Análise de segurança

A auditoria identificou dois pontos importantes:

1. O servidor permite listar compartilhamentos SMB sem autenticação.
2. O compartilhamento `tmp` permite conexão e gravação de arquivos sem autenticação.

O segundo ponto representa um risco mais significativo, pois usuários não autenticados podem armazenar arquivos no compartilhamento.

Em um ambiente corporativo, uma configuração semelhante poderia facilitar o armazenamento não autorizado de arquivos e o uso indevido de recursos do servidor.

O teste foi limitado à transferência de um arquivo inofensivo criado exclusivamente para a auditoria.

## 8. Recomendações

- Desabilitar o acesso anônimo quando não houver necessidade operacional.
- Exigir autenticação nos compartilhamentos SMB.
- Revisar e restringir permissões de leitura e escrita.
- Permitir acesso somente a usuários e máquinas autorizados.
- Restringir as portas 139 e 445 por meio de regras de firewall.
- Manter o Samba atualizado e utilizar versões suportadas.
- Monitorar acessos e operações realizadas nos compartilhamentos.

## 9. Conclusão

A análise SMB confirmou que a máquina Metasploitable 2 possui as portas 139 e 445 abertas, permitindo a comunicação com o serviço Samba.

Durante a enumeração, foi possível listar compartilhamentos sem autenticação. Posteriormente, um teste controlado comprovou que o compartilhamento `tmp` permitia a conexão anônima e a transferência de arquivos.

Essa foi a principal descoberta da etapa SMB, demonstrando a importância de configurar corretamente a autenticação e as permissões de compartilhamento em ambientes corporativos.

Todos os testes foram realizados exclusivamente no laboratório virtual isolado, com finalidade educacional e de auditoria.
FIM_RELATORIO
