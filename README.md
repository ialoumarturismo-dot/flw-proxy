# FLW Proxy - CORS Bypass para API FlwChat

## Descrição

Proxy HTTP reverso minimalista que permite aos frontends SPA (hospedados em `*.solutionprime.com.br`) consumirem a API do FlwChat (`api.flw.chat`) sem bloqueio por CORS.

O browser não permite que um frontend em `hub.solutionprime.com.br` chame diretamente `api.flw.chat` por questões de Same-Origin Policy. Este proxy intercepta as requisições localmente, adiciona os headers CORS necessários e redireciona para a API FlwChat via HTTPS.

## Arquitetura

```
Browser (SPA)
    |
    v
Nginx (hub.solutionprime.com.br/flw-api/*)
    |
    v
flw-proxy (127.0.0.1:3099) ← Este serviço
    |
    v
api.flw.chat (HTTPS)
```

## Stack

- **Runtime**: Node.js (módulos nativos `http` e `https`, zero dependências)
- **Porta**: 3099 (bind apenas em 127.0.0.1 — NÃO exposto externamente)
- **PM2**: Processo `flw-proxy`

## Como funciona

1. Recebe requisição HTTP do Nginx
2. Adiciona headers CORS (`Access-Control-Allow-Origin: *`)
3. Trata preflight OPTIONS com 204
4. Faz proxy da requisição para `api.flw.chat` (HTTPS)
5. Copia headers de autorização e content-type
6. Retorna a resposta com headers CORS

## Quem usa

- **Loumar Hub** (`hub.solutionprime.com.br/flw-api/*`)
- **Ticket Loko** (`lojaticketloko.solutionprime.com.br/flw-proxy/*`)
- Qualquer SPA interna que precise acessar a API FlwChat

## Configuração Nginx

```nginx
location /flw-api/ {
    proxy_pass http://127.0.0.1:3099/;
    proxy_set_header Host api.flw.chat;
    proxy_set_header X-Real-IP $remote_addr;
}
```

## Deploy

```bash
# Servidor: root@72.60.5.161
# Diretório: /opt/flw-proxy/
pm2 restart flw-proxy
```

## Segurança

- Bind apenas em `127.0.0.1` — inacessível externamente
- Não armazena dados, não tem estado, não tem banco
- Headers de autorização são repassados mas nunca logados
- Certificado TLS auto-assinado presente (flw-proxy-cert.pem) mas não utilizado atualmente (proxy é HTTP, Nginx/Traefik fazem TLS)

## Dependências

Nenhuma. Usa apenas módulos nativos do Node.js (`http`, `https`).

## Criticidade

**ALTA** — Se cair, TODOS os frontends que dependem da API FlwChat param de funcionar (consultas de contatos, sessões de chat, etc).
