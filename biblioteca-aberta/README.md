# Biblioteca Aberta — portal público e PWA

Portal público de projetos e iniciativas da Biblioteca do IFMG Campus Sabará.

## Acesso
- Página inicial do repositório: https://bibliotecaifmgsabara.github.io/
- Biblioteca Aberta: https://bibliotecaifmgsabara.github.io/biblioteca-aberta/

## Instalação como aplicativo
A área Biblioteca Aberta possui manifesto próprio em `biblioteca-aberta/manifest.webmanifest` e service worker em `biblioteca-aberta/service-worker.js`. Em navegadores compatíveis, o botão **Instalar aplicativo** aparece quando o navegador oferece a instalação. Em dispositivos que não exibem esse recurso, use o menu do navegador e escolha “Adicionar à tela inicial”.

O service worker tem escopo restrito a `/biblioteca-aberta/`, mantém os arquivos essenciais e os dados públicos em cache e oferece fallback para abrir a página quando estiver sem conexão. A primeira visita exige internet para carregar os recursos externos e instalar o cache.

A página inicial do repositório mantém seu próprio manifesto e service worker. O PWA da Biblioteca Aberta não substitui nem altera o escopo do PWA da página inicial.

## Conteúdo
- `index.html`: interface responsiva, filtros e orientação de instalação.
- `dados/projetos.json`: fonte de dados dos cards públicos.
- `manifest.webmanifest`: identificação e parâmetros de instalação.
- `service-worker.js`: cache e fallback offline.

## Situação dos projetos
O catálogo diferencia propostas em planejamento, iniciativas em desenvolvimento, serviços e projetos pausados. O projeto Um Trem de Cinema está identificado como temporariamente pausado; seu site permanece acessível como registro histórico, sem indicação de programação ativa.

## Privacidade e escopo
- Não há login, formulário, banco de dados ou coleta de dados pessoais.
- Ferramentas internas de gestão e monitoramento não integram o portal público.
- A Biblioteca Aberta apresenta iniciativas e propostas, mas não substitui os registros e procedimentos institucionais próprios de cada projeto.
