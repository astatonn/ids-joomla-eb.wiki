# Template Padrão Digital de Governo para Joomla Exército Brasileiro!

Template para o gerenciador de conteúdos Joomla! baseado no Padrão Digital de Governo instituído pela [Portaria Nº 540, de 8 de setembro de 2020 - Secretaria de Governo/Presidência da República](https://www.in.gov.br/en/web/dou/-/portaria-n-540-de-8-de-setembro-de-2020-276907456).

O projeto é distribuído como um **pacote único** (`pkg_ids_joomla_eb.zip`) com o template, dois componentes e seis módulos, que são instalados e atualizados juntos.

> **Vai atualizar o Joomla 5 para o Joomla 6?** Instale a versão **3.1.0** deste pacote **antes**. As versões anteriores derrubam o site no Joomla 6 com o erro `Trait "Joomla\CMS\MVC\Model\DatabaseAwareTrait" not found`.
>
> **Já atualizou e o site saiu do ar?** O painel administrativo continua funcionando: veja [Site fora do ar depois do Joomla 6](#site-fora-do-ar-depois-do-joomla-6).

**Sumário:** [Requisitos](#requisitos) · [Instalação](#instalação) · [Atualizar para o Joomla 6](#atualizar-para-o-joomla-6) · [Primeiros passos](#primeiros-passos) · [Parâmetros do template](#parâmetros-do-template) · [Posições](#posições) · [Layouts](#layouts) · [Módulos do pacote](#módulos-do-pacote) · [Componentes](#componentes) · [Avisos de atualização](#avisos-de-atualização) · [Docker](#docker-configuração-do-joomla-com-docker) · [Problemas comuns](#problemas-comuns)

## Requisitos

### Software
- Joomla 5.4 ou superior (testado em 5.4.1, 5.4.10, 6.0.1 e 6.2.0)
- PHP 8.1.0 ou superior (o Joomla 6 exige PHP 8.3)

### Databases
- MySQL 8.0.13 ou superior
- MariaDB 10.4.0 ou superior

Os componentes Aniversariantes e PagTesouro foram testados em MySQL/MariaDB.

### Web Server
- Apache 2.4
- Nginx 1.21 ou superior
- Microsoft IIS 10

Não é necessário ativar o plugin *Behaviour - Backward Compatibility 6*: o pacote não usa nenhuma API antiga do Joomla.

## Novidades da versão 3.1.0

- ✨ **Joomla 6**: primeira versão realmente compatível, sem depender do plugin de compatibilidade.
- ✨ **Avisos de atualização dentro do Joomla**: no painel inicial e em *Sistema → Atualizar → Extensões*, com botão **Changelog**.
- ✨ **Opções do template em seis abas** (Identidade, Aparência, Menu, Rodapé, Redes sociais, Cidadão e cookies) e nomes amigáveis para posições e layouts.
- ✨ **Módulos com o prefixo "IDS Gov"** na lista de tipos de módulo; Links e Vídeos viraram listas sem limite fixo (os dados antigos são convertidos sozinhos).
- ✨ **Botão Leia Mais** pode apontar para uma categoria de artigos, um item de menu ou um endereço.
- 🔧 **Aniversariantes**: corrigido o erro fatal do Joomla 6, data digitada em dd/mm/aaaa e lista ordenada pelo dia do aniversário.
- 🔧 **PagTesouro**: componente refeito; o pacote "3.0.0" não instalava.

Lista completa: [CHANGELOG.md](https://github.com/astatonn/ids-joomla-eb/blob/master/CHANGELOG.md).

## Instalação

No painel administrativo do Joomla, abra **Sistema → Instalar → Extensões** e escolha uma das formas abaixo.

### Opção 1: Instalar da URL (recomendado)

Na aba **Instalar da URL**, cole o endereço abaixo e clique em **Verificar e instalar**:

```
https://github.com/astatonn/ids-joomla-eb/releases/latest/download/pkg_ids_joomla_eb.zip
```

Este endereço sempre aponta para a versão mais recente e não depende do limite de upload do PHP.

### Opção 2: Enviar o arquivo

- Baixe o `pkg_ids_joomla_eb.zip` da [última release](https://github.com/astatonn/ids-joomla-eb/releases/latest).
- Na aba **Enviar arquivo de pacote**, arraste o arquivo para a tela.
- O arquivo tem cerca de 8 MB. Se o Joomla recusar pelo tamanho, aumente `upload_max_filesize` e `post_max_size` no `php.ini` ou use a opção 1.

O *Download ZIP* do GitHub (botão **Code**, arquivo `ids-joomla-eb-master.zip`) também é um pacote instalável e pode ser enviado da mesma forma.

### Opção 3: Linha de comando

Na pasta do Joomla, no servidor:

```bash
php cli/joomla.php extension:install --url=https://github.com/astatonn/ids-joomla-eb/releases/latest/download/pkg_ids_joomla_eb.zip
```

### Atualizar uma instalação existente

Instale o pacote por cima, de qualquer uma das formas acima, ou use o aviso de atualização do próprio Joomla (veja [Avisos de atualização](#avisos-de-atualização)). Nada é perdido: aniversariantes, UASGs e serviços cadastrados, módulos publicados e as opções do template são preservados.

> As instruções antigas desta página mandavam instalar cada componente e módulo pela opção **Instalar de pasta**. Isso não é mais necessário nem recomendado: o pacote instala e atualiza tudo de uma vez, e o Joomla passa a avisar quando houver versão nova.

## Atualizar para o Joomla 6

A ordem importa:

1. Com o site ainda no Joomla 5.4, instale a versão **3.1.0** do pacote.
2. Confira o site.
3. Atualize o Joomla para a versão 6 em **Sistema → Atualizar → Joomla**. A verificação pré-atualização do Joomla já mostra este pacote como compatível.

O guia completo está em [MIGRATION.md](https://github.com/astatonn/ids-joomla-eb/blob/master/MIGRATION.md).

### Site fora do ar depois do Joomla 6

Se o Joomla foi atualizado para a versão 6 com o pacote 1.x/2.x instalado, o site mostra erro 500 e o log do servidor registra:

```
PHP Fatal error: Trait "Joomla\CMS\MVC\Model\DatabaseAwareTrait" not found in
.../administrator/components/com_aniversariantes/src/Service/Html/ANIVERSARIANTES.php on line 25
```

O painel administrativo (`/administrator`) continua funcionando.

1. **Paliativo imediato:** em **Conteúdo → Módulos do site**, despublique o módulo *Seção de Aniversariantes do Mês*. O site volta a abrir.
2. **Correção definitiva:** instale a 3.1.0 pelo painel com a [opção 1](#opção-1-instalar-da-url-recomendado).
3. Publique o módulo de aniversariantes novamente.

Se nem o painel abrir, use a [opção 3](#opção-3-linha-de-comando) pelo terminal do servidor. Detalhes em [MIGRATION.md → Meu site saiu do ar](https://github.com/astatonn/ids-joomla-eb/blob/master/MIGRATION.md#meu-site-saiu-do-ar-depois-de-atualizar-para-o-joomla-6).

## Primeiros passos

1. **Ative o template:** em **Sistema → Estilos de templates do site**, marque *IDS Gov - Exército Brasileiro* como padrão (estrela) e abra o estilo para configurar.
2. **Configure as abas do estilo** (veja [Parâmetros do template](#parâmetros-do-template)).
3. **Publique os menus** nas posições do template com os layouts indicados (veja [Posições](#posições)).
4. **Crie os módulos do pacote** em **Conteúdo → Módulos do site → Novo**: todos começam com **IDS Gov**.

## Parâmetros do template

Os parâmetros ficam em **Sistema → Estilos de templates do site → IDS Gov - Exército Brasileiro**, organizados em seis abas. Campos que dependem de outro só aparecem quando fazem sentido (por exemplo, o endereço do link da logo só aparece quando se escolhe um endereço personalizado).

### Identidade
- **Título do site**: identifica o site, sistema ou aplicativo. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Subtítulo**: descrição associada ao título. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Assinatura**: subcategoria ou descrição relacionada à marca. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Título na aba do navegador**: como o nome do site aparece na aba.
- **Logo do cabeçalho**: marca exibida no cabeçalho. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Ao clicar na logo**: sem link, página inicial ou endereço personalizado.
  - **Endereço do link da logo**: usado quando a opção acima é um endereço personalizado.

### Aparência
- **Tema de cores**: verde, azul, amarelo ou vermelho.
- **Largura do conteúdo**: fixa ou fluida (expande para preencher a tela). [Referência](https://www.gov.br/ds/components/menu?tab=desenvolvedor)

### Menu
- **Tipo de menu**: vertical (menu lateral) ou horizontal.
- **Abertura do menu lateral**: flutuante (sobre o conteúdo) ou empurrando (desloca o conteúdo). [Referência](https://www.gov.br/ds/components/menu?tab=desenvolvedor)
- **Topo do menu lateral**: logo e título, apenas logo ou apenas título. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Texto no rodapé do menu**: informações legais exibidas no rodapé do menu lateral. [Referência](https://www.gov.br/ds/components/menu?tab=desenvolvedor)

### Rodapé
- **Cor do rodapé**: escuro ou claro. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)
- **Logo do rodapé**: marca exibida no rodapé. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)
- **Selo Acesso à Informação**: link para o site Acesso à Informação. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)
- **Marca do Governo Federal**: pode ser desativada no período de defeso eleitoral. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)
  - **Imagem da marca do Governo**: imagem usada quando a marca está ativada.
- **Informações legais**: texto exibido no rodapé. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)

### Redes sociais
- **Exibir redes sociais**: bloco exibido no menu lateral e no rodapé. [Referência](https://www.gov.br/ds/components/menu?tab=desenvolvedor)
  - **Instagram**, **X (Twitter)**, **Facebook** e **YouTube**: endereço de cada perfil (deixe em branco para ocultar).

### Cidadão e cookies
- **Bloco Ouvidoria e Acesso à Informação**: bloco "Atendimento ao Cidadão" com referências ao Fala.BR. [Referência](https://www.gov.br/governodigital/pt-br/legislacao/gov-br/gov_br_manual_de_diretrizes.pdf)
  - **Código SIORG do órgão**: preenche automaticamente o órgão no Fala.BR. Lista disponível no [Siorg Cidadão](https://siorg.gov.br/siorg-cidadao-webapp/resources/app/consulta-estrutura.html).
- **Aviso de cookies**: exibe a barra de aviso sobre o uso de _cookies_. [Referência](https://www.gov.br/ds/components/cookiebar?tab=desenvolvedor)
  - **Mensagem do aviso**: texto exibido na barra.
  - **Texto do botão de ciência**: texto do botão primário.
  - **Botão "Leia mais"**: botão secundário com link para a política de _cookies_.
    - **Texto do botão "Leia mais"** e **Link do botão "Leia mais"**.

## Posições

Ao escolher a posição de um módulo, o Joomla mostra o nome amigável com o nome técnico entre colchetes.

| Nome no Joomla | Posição | O que publicar |
|----------------|---------|----------------|
| Cabeçalho: Acesso Rápido | `menuacesso` | Módulo *Menu* com o layout *Acesso Rápido* |
| Cabeçalho: Busca | `search` | Módulo *Busca Inteligente* |
| Menu principal: itens | `menu-body` | Módulo *Menu* com o layout *Menu principal (multinível)* ou *Menu principal (um nível)* |
| Menu principal: logos | `menu-logos` | Módulo *Menu* com o layout *Logos do menu* (preencha *Imagem do link* em cada item) |
| Menu principal: links / barra horizontal | `menu-links` | Módulo *Menu* com o layout *Links do menu* (também usado pelo menu horizontal) |
| Página: topo, largura total | `main-top` | Banners, destaques, popup |
| Página: trilha de navegação | `breadcrumbs` | Módulo *Trilha de navegação* |
| Conteúdo: acima | `content-top` | Módulos acima do conteúdo (ex.: *Menu* com o layout *Cartões*) |
| Conteúdo: abaixo | `content-bottom` | Módulos abaixo do conteúdo |
| Página: fim, largura total | `main-bottom` | Módulos no fim da página, antes do rodapé |
| Rodapé: mapa do site | `menumapa` | Módulo *Menu* com o layout *Mapa do site* |
| Página de erro: busca | `error-search` | Módulo *Busca Inteligente* com o layout *Busca da página de erro* |
| Depuração | `debug` | Módulos exibidos quando a depuração do Joomla está ativa |

Ícones [Font Awesome 5](https://fontawesome.com/v5/search?m=free) podem ser informados no campo *Classe do ícone do link* de cada item de menu (por exemplo `fa-newspaper`).

## Layouts

O layout alternativo é escolhido na aba **Avançado** de cada módulo (campo *Layout*).

| Módulo do Joomla | Layout | Uso |
|------------------|--------|-----|
| Menu | Menu principal (multinível) | Menu lateral com submenus (`menu-body`) |
| Menu | Menu principal (um nível) | Menu lateral só com o primeiro nível (`menu-body`) |
| Menu | Links do menu | Links no rodapé do menu e barra horizontal (`menu-links`) |
| Menu | Logos do menu | Logos no rodapé do menu (`menu-logos`) |
| Menu | Acesso Rápido | Atalhos no cabeçalho (`menuacesso`) |
| Menu | Mapa do site | Colunas de links no rodapé (`menumapa`) |
| Menu | Cartões (cards) | Cartões com ícone nas posições de conteúdo |
| Banners | Carrossel gov.br | Banners em carrossel |
| Busca Inteligente | Busca da página de erro | Busca na página de erro (`error-search`) |

O template também traz visualizações próprias (padrão gov.br) para: artigo, blog de categoria, lista de artigos por _tag_, resultados da busca, trilha de navegação, últimas notícias (com o cabeçalho baseado na categoria), destaques e paginação.

## Módulos do pacote

Todos aparecem em **Conteúdo → Módulos do site → Novo** com o prefixo **IDS Gov**.

### IDS Gov - Aniversariantes
Exibe os aniversariantes cadastrados no componente Aniversariantes.
- **Título da seção**
- **Quais aniversariantes exibir**: do mês atual, somente os de hoje, ou de hoje e dos próximos dias (com **Quantidade de dias**).
- **Exibir dia e mês**
- **Quando não houver aniversariantes**: exibir uma mensagem ou ocultar o módulo.

"Hoje" segue o fuso horário configurado no site (*Sistema → Configuração global → Servidor*).

### IDS Gov - Links
Seção com título e links em cartões com ícone ou em lista compacta.
- **Título da seção** e **Formato** (cartões com ícone ou lista compacta).
- **Links**: lista que cresce conforme a necessidade (botão **+**). Cada link tem nome, endereço, ícone (escolhido por nome, sem ícone ou classe personalizada) e a opção de abrir em nova aba.

Os links cadastrados nas versões antigas (12 campos fixos) são convertidos automaticamente.

### IDS Gov - Popup (imagem ou aviso)
Janela com imagem e/ou texto ao abrir a página.
- **Imagem**, **Descrição da imagem** (texto alternativo) e **Link da imagem**.
- **Texto**: editor com os botões habituais do Joomla.
- **Exibir o popup**: sempre, uma vez por visita ou uma vez por dia.
- **Fechar sozinho** (com **Fechar depois de (segundos)**) e **Fechar ao clicar fora**. A tecla Esc também fecha.

### IDS Gov - Instagram
- **Perfil do Instagram**: aceita `perfil`, `@perfil` ou o endereço completo.
- **Largura máxima (px)**.

O conteúdo vem direto do `instagram.com`, no navegador do visitante. Em redes que bloqueiam o Instagram (comum em intranets) aparece apenas o link para o perfil.

### IDS Gov - Botão Leia Mais
Botão para a página com todas as notícias.
- **Texto do botão**.
- **Destino do botão**: categoria de artigos (todas as notícias da categoria), item de menu ou endereço personalizado.
- **Abrir em nova aba** e **Exibir o botão**.

Publique o módulo logo abaixo do módulo de notícias, na mesma posição.

### IDS Gov - Vídeos (YouTube)
Carrossel de vídeos do YouTube.
- **Título da seção**.
- **Vídeos**: lista sem limite fixo. Aceita links `youtube.com/watch`, `youtu.be`, Shorts e transmissões ao vivo.
- **Largura** e **Altura** de cada vídeo, **Movimento automático** e **Segundos por vídeo**.

Os vídeos cadastrados nas versões antigas são convertidos automaticamente.

## Componentes

### Aniversariantes
- Cadastro em **Componentes → Aniversariantes**: posto/graduação (lista agrupada), nome e data de nascimento no formato **dd/mm/aaaa**.
- Filtros por mês e por posto/graduação; ordenação pelo calendário (dia e mês).
- Página pública: crie um item de menu do tipo **Aniversariantes → Lista de aniversariantes**.
- O módulo *IDS Gov - Aniversariantes* mostra os dados cadastrados aqui.

### PagTesouro
- Cadastre as **UASGs** (nome, código do órgão e código da UG) e depois os **Serviços** de cada UASG (nome e código) em **Componentes → PagTesouro**.
- Publique o formulário criando um item de menu do tipo **PagTesouro → Formulário de pagamento (GRU)**.
- O contribuinte escolhe a UASG e o serviço, informa o CPF/CNPJ (validado antes do envio, inclusive CNPJ alfanumérico) e é levado ao PagTesouro para emitir a GRU.
- Com uma única UASG ou serviço publicado, ele já vem selecionado.

## Avisos de atualização

O Joomla consulta o repositório e **avisa dentro do painel** quando há versão nova:

- no **Painel inicial**, no bloco de notificações;
- em **Sistema → Atualizar → Extensões**, com o botão **Changelog** mostrando o que mudou;
- na **verificação pré-atualização** do Joomla, que informa se o pacote é compatível com a versão de destino.

Com o pacote instalado aparece **um único aviso**, o do pacote, que atualiza tudo de uma vez. O Joomla confere o checksum (SHA-256/SHA-512) do arquivo baixado.

Para os avisos funcionarem, o **servidor** precisa acessar `raw.githubusercontent.com` e `github.com`. Se a rede usa proxy, configure-o em **Sistema → Configuração global → Servidor → Proxy**.

Não apareceu o aviso? Em **Sistema → Atualizar → Extensões** clique em **Verificar atualizações**. Se necessário, em **Sistema → Atualizar → Sites de atualização**, confira se *IDS Joomla EB* está ativo e use **Reconstruir**.

## Docker: Configuração do Joomla com Docker

O repositório traz um `compose.yaml` que sobe o Joomla com MySQL e instala o pacote automaticamente.

### Requisitos

- [Docker Engine](https://docs.docker.com/engine/install/) ou [Docker Desktop](https://docs.docker.com/desktop/)
- [Docker Compose](https://docs.docker.com/compose/install/) (já incluído no Docker Desktop e no plugin `docker compose`)
- [Git](https://git-scm.com/) e PHP 8.1+ (somente para gerar o pacote a partir do código)

### Configuração

1. **Baixe o repositório:**

```bash
git clone https://github.com/astatonn/ids-joomla-eb.git
cd ids-joomla-eb
```

2. **Gere o pacote** (opcional; sem este passo o Joomla sobe sem o pacote e você pode instalá-lo pelo painel):

```bash
php build/build.php
```

3. **Suba os containers:**

```bash
docker compose up --build
```

   Acrescente `-d` para rodar em segundo plano.

4. **Acesse o Joomla** em <http://localhost:8080>. O painel fica em `/administrator` (usuário `joomla`, senha `joomla@secured`).

5. **Ative o template** em **Sistema → Estilos de templates do site**, marcando *IDS Gov - Exército Brasileiro* como padrão.

Variáveis úteis:

```bash
JOOMLA_PORT=8081 docker compose up --build                       # outra porta
JOOMLA_IMAGE=joomla:5.4-php8.3-apache docker compose up --build  # outra versão do Joomla
```

As credenciais do banco ficam no `compose.yaml` e servem apenas para uso local.

## Problemas comuns

**Erro 500 no site depois de atualizar para o Joomla 6.** Veja [Site fora do ar depois do Joomla 6](#site-fora-do-ar-depois-do-joomla-6).

**"O arquivo enviado excede o tamanho máximo".** O pacote tem cerca de 8 MB. Use **Instalar da URL** ou aumente `upload_max_filesize` e `post_max_size` no PHP.

**O botão "Leia mais" não leva a lugar nenhum.** No módulo *IDS Gov - Botão Leia Mais*, em **Destino do botão**, escolha *Categoria de artigos* e selecione a categoria das notícias.

**Os campos de sim/não mostram "Nunca".** O pacote pt-BR oficial do Joomla traduz o "Não" genérico como "Nunca". A partir da 3.1.0 os formulários deste pacote usam textos próprios ("Sim" e "Não").

**O módulo do Instagram mostra só um link.** A rede bloqueia o `instagram.com` (comum em intranets).

Outros casos em [MIGRATION.md → Problemas comuns](https://github.com/astatonn/ids-joomla-eb/blob/master/MIGRATION.md#problemas-comuns). Dúvidas: [Issues](https://github.com/astatonn/ids-joomla-eb/issues) ou [Discord](https://discord.gg/tfUnXT3QcD).

## Planejado

- [ ] Plugin: Criar plugin semelhante ao Tabs.
- [ ] Integração: Implementar funcionalidade com o Phoca Download.

## Contribuições
Este espaço está aberto a contribuições da comunidade. Sinta-se livre para enviar _pull requests_ ou relatar falhas ou sugestões. Alterações de código devem ser feitas em `src/` (os arquivos em `packages/` são gerados por `php build/build.php`); veja a seção *Desenvolvimento* do [README](https://github.com/astatonn/ids-joomla-eb#desenvolvimento).

## Contribuidores

Agradecemos a todos que contribuíram para este projeto!
<table border="0">
  <tr>
    <td align="center">
        <a href="https://github.com/joao-pedro-rdo">
    <img src="https://avatars.githubusercontent.com/u/122635721?v=4" style="border-radius: 50%; border: 3px solid #4CAF50; height: 100px;" alt="João Pedro Ramos" />
    <br />
    <sub><b>João Pedro Ramos</b></sub>
    <br />
    <sub><b>Docker Container</b></sub>
  </a>
    </td>
    <td align="center">
       <a href="https://github.com/HenriqueMichelsVoicolesco">
    <img src="https://avatars.githubusercontent.com/u/50555545?v=4" style="border-radius: 50%; border: 3px solid #4CAF50; height: 100px;" alt="Henrique Michels Voicolesco" />
    <br />
    <sub><b>Henrique Michels Voicolesco</b></sub>
    <br />
    <sub><b>Módulo PopUp</b></sub>
  </a>
    </td>
         <td align="center">
       <a href="https://github.com/vieiranetodev">
    <img src="https://avatars.githubusercontent.com/u/147254493?v=4" style="border-radius: 50%; border: 3px solid #4CAF50; height: 100px;" alt="José Vieira Neto" />
    <br />
    <sub><b>José Vieira Neto</b></sub>
    <br />
    <sub><b>Moderador Discord</b></sub>
  </a>
    </td>
              <td align="center">
       <a href="https://github.com/vicariskr">
    <img src="https://avatars.githubusercontent.com/u/84245596?v=4" style="border-radius: 50%; border: 3px solid #4CAF50; height: 100px;" alt="Gabriel Augusto Vicari" />
    <br />
    <sub><b>Gabriel Augusto Vicari</b></sub>
    <br />
    <sub><b>Documentação (README/Wiki)</b></sub>
  </a>
    </td>
  </tr>
</table>
