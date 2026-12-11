# Site Currículo pessoal

Site simples criado apenas para ter algo no meu domínio principal. Criei tudo em apenas um hora e agora que estou me aventurando no mundo dos freelances internacionais, pretendo aprimorar algumas coisinhas por aqui.


## Base para site estáticos
Apesar de ser um site-currículo meu, a estrutura é genérica e pode ser usada da mesma forma para qualquer site estático. Apenas cole seu html e mande um `docker run ...`

## Suba seu site estático usando esse repo como guia
1. `git clone ...`.
2. Apague qualquer arquivo `*.html`, e os assets.
3. Coloque seus arquivos estáticos como quiser (html, imagens, estilos e scripts).
4. Certifique-se de que seu `index.html` está no root directory (assim como o meu está hoje).
5. `docker build -t myimage:tag .`
6. `docker run -d -p 80:80 myimage`
7. Awesome! 

## Precisa de uma mão?
Fale cmg no meu gmail: igorcedrolb

## Páginas públicas da Ailin e Google OAuth

Implementação e validação locais realizadas em 11/12/2026 na branch
`feat/ailin-public-pages`. A publicação do site permanece uma etapa separada.
Arquivos: `ailin/index.html`, `ailin/privacy.html` e
`ailin/styles.css`, sem JavaScript, dependências ou rastreamento incorporado.
O `.dockerignore` impede que Git, documentação operacional e arquivos locais de
desenvolvimento sejam incluídos na imagem pública pelo `COPY .` existente.

| Campo Google | Valor |
| --- | --- |
| Página inicial | https://igorcedro.com.br/ailin/ |
| Política de privacidade | https://igorcedro.com.br/ailin/privacy.html |
| Domínio autorizado | igorcedro.com.br |

Essas são as URLs finais previstas; as páginas ainda não foram publicadas.

### Tratamento de IA e retenção

Em 11/12/2026, o proprietário confirmou treinamento desativado, uso da assinatura
ChatGPT/Codex Enterprise com retenção padrão e API OpenAI no Hindsight, com modelo
informado como `luna-6`. O ID técnico do modelo não foi inspecionado nem alterado;
não é necessário divulgá-lo nas páginas públicas.

A política incorpora essas confirmações e não contém mais o aviso de rascunho por
falta de identificação da rota de IA. A retenção Enterprise depende das condições
do workspace; não foi atribuído um número de dias não confirmado. A API tem regras
próprias, incluindo monitoramento de abuso por até 30 dias por padrão, com exceções.
Não se declara Zero Data Retention ou equivalência entre assinatura e API.

Continuam distintos histórico, memória, logs, Telegram e backups. O bloqueio
automático de turnos com ferramentas de e-mail não exclui histórico, registros
antigos, ferramentas explícitas ou todos os turnos posteriores. O procedimento de
exclusão descrito é manual, por solicitação, sem prazo único inventado ou alegação
de teste já realizado. As confirmações do proprietário não são uma nova auditoria
de produção. Não foram consultados inventários privados, autenticação ou conversas.

Base técnica: checkout irmão `hermes-vps-infra`, documentos `status`, `email`,
`email-triage`, `calendar`, `n8n`, `hindsight`, `hermes` e `operations`, configuração
pública e bloqueio `focused_hindsight`. São registros, não nova auditoria de produção.
Referências oficiais consultadas em 11/12/2026:
[Branding Google](https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification),
[Uso Limitado](https://developers.google.com/terms/api-services-user-data-policy),
[Google Workspace e IA](https://developers.google.com/workspace/workspace-api-user-data-developer-policy),
[Codex por assinatura](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan),
[privacidade Enterprise](https://openai.com/enterprise-privacy/) e
[controles de dados da API OpenAI](https://developers.openai.com/api/docs/guides/your-data).

### Build e validação local

O Dockerfile usa `nginx:alpine`; o nginx existente resolve `index.html` em
diretórios. Não é necessário alterar DNS, escopos ou expor n8n/Hermes.

```bash
docker build -t igorcedro-ailin:local .
docker run -d --name igorcedro-ailin-preview -p 127.0.0.1:8087:80 igorcedro-ailin:local
for caminho in / /ailin/ /ailin/privacy.html /ailin/styles.css; do
  curl --fail --output /dev/null "http://127.0.0.1:8087$caminho"
done
docker rm -f igorcedro-ailin-preview # somente o container temporário criado acima
```

Validação realizada: build, healthcheck, HTTP 200 e conteúdo exato nos quatro
caminhos; HTML, links, âncoras e CSS; Chromium em 1440/390/320 pixels, revisão visual,
teclado e contraste amostrado mínimo de 10,71:1 no fundo principal. Sem rolagem
horizontal ou recursos externos nas páginas Ailin. Git/README antes expostos pelo
build retornam 404 após o `.dockerignore`. Container temporário removido.
Portfólio, CSS original, Dockerfile e nginx preservados byte a byte;
`git diff --check` passou. O nginx existente avisa sobre `server_name localhost`
duplicado, mas sintaxe e rotas passaram. Sem teste em dispositivo real/leitor de
tela, auditoria de produção, alteração de credenciais ou envio ao Telegram.

### Publicação posterior — somente após autorização

Revisar a política atualizada acima. Depois de autorização e da versão final
registrada em Git, no checkout do site, publicar uma tag única, nunca sobrescrita:

```bash
test -z "$(git status --porcelain)"
igorcedro_release="ailin-$(git rev-parse --short=12 HEAD)"
docker build -t "ghcr.io/igorlb/igorcedro.com.br:$igorcedro_release" .
docker push "ghcr.io/igorlb/igorcedro.com.br:$igorcedro_release"
```

Use a autenticação privada existente do GHCR e registre o digest retornado.
O Compose do checkout irmão `Contabo-Personal-Server-Config` tem o serviço
`igorcedro` com `ghcr.io/igorlb/igorcedro.com.br:latest` e domínio/HTTPS configurados.
No VPS, registre a imagem anterior e os IDs/inícios/reinícios dos serviços.
Prepare fora do Git um override persistente `igorcedro-release.compose.yml`:

```yaml
services:
  igorcedro:
    image: ghcr.io/igorlb/igorcedro.com.br@sha256:DIGEST_DA_RELEASE
```

Substitua pelo digest real. No diretório usado pela infraestrutura, preservando o
mesmo projeto/opções Compose da instalação, atualizar somente `igorcedro`:

```bash
docker compose -f docker-compose.yml -f igorcedro-release.compose.yml pull igorcedro
docker compose -f docker-compose.yml -f igorcedro-release.compose.yml up -d --no-deps igorcedro
```

Mantenha o override em operações futuras. Confira HTTPS e os quatro caminhos,
além dos IDs/inícios/reinícios dos demais serviços. Não use `down`, `prune` ou
atualização geral. Rollback: restaure o digest anterior no override e reaplique
somente `igorcedro` com `--no-deps`.

Com as páginas definitivas no ar, preencha os campos Google da tabela e conclua
Audience **In production**, mantendo os escopos. As páginas não verificam o app
nem alteram permissões. Reconecte separadamente os Gmail afetados no n8n e confira
novamente após mais de sete dias; preserve a credencial Calendar.
