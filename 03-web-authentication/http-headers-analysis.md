
# Análise dos Cabeçalhos HTTP

## Objetivo
Identificar informações técnicas divulgadas
pelo servidor Web.

## Comando utilizado
curl -I http://192.168.56.101

## Resultados encontrados

- HTTP: 200 OK
- Servidor: Apache 2.2.8 (Ubuntu)
- PHP: 5.2.4
- Content-Type: text/html
- DAV: anunciado pelo servidor

## Análise técnica

O servidor divulga informações sobre suas
tecnologias e versões através dos cabeçalhos HTTP.

As versões identificadas são antigas e devem
ser avaliadas quanto à existência de vulnerabilidades
conhecidas e ausência de suporte de segurança.

## Recomendações

- Atualizar Apache e PHP para versões suportadas.
- Remover cabeçalhos que revelem informações
  desnecessárias sobre tecnologias.
- Revisar a configuração do WebDAV.
- Implementar HTTPS.
- Realizar avaliações periódicas de segurança.

## Conclusão

A análise dos cabeçalhos permitiu identificar
as tecnologias utilizadas pelo servidor e
possíveis pontos de melhoria na configuração.
