# Simulador de investimento em gado

Aplicação estática do simulador, empacotada em uma imagem Docker com Nginx para deploy pelo EasyPanel.

## Deploy no EasyPanel

1. Crie uma aplicação a partir do repositório `automacaopaivaimobiliaria26/simuladorgado`.
2. Selecione a branch `main` e o método de build por `Dockerfile` na raiz.
3. Configure a porta interna `80`.
4. No domínio `www.paivanegociosimobiliarios.com.br`, configure o caminho `/simuladorgado` para encaminhar ao serviço. O Nginx aceita encaminhamento com o prefixo preservado ou removido (StripPrefix).
5. Habilite HTTPS pelo proxy do EasyPanel/Traefik e faça o deploy.

O caminho final esperado é `https://www.paivanegociosimobiliarios.com.br/simuladorgado`. O endpoint `/health` responde `ok` para verificações de saúde do container.

## Premissas e privacidade

As edições são gravadas no `localStorage` do navegador sob a chave `gadoSimulatorPremissas`. Cada navegador e dispositivo mantém seu próprio conjunto de dados. O container não recebe nem armazena premissas; limpar os dados do site no navegador remove as edições locais.

## Atualizações

Ao atualizar `index.html` ou os arquivos Docker no branch `main`, o EasyPanel pode reconstruir a imagem a partir do repositório. O simulador usa a biblioteca XLSX do CDN jsDelivr para importar e exportar planilhas; esses recursos dependem de acesso do navegador à internet.
