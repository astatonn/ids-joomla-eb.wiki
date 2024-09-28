# Template Padrão Digital de Governo para Joomla Exército Brasileiro!

Template para o gerenciador de conteúdos Joomla! baseado no Padrão Digital de Governo instituído pela [Portaria Nº 540, de 8 de setembro de 2020 - Secretaria de Governo/Presidência da República](https://www.in.gov.br/en/web/dou/-/portaria-n-540-de-8-de-setembro-de-2020-276907456).

## Requerimentos

### Software
- PHP 8.1.0 ou superior

### Databases
- MySQL 8.9.13 ou superior
- MariaDB 10.4.0 ou superior
- PostgreSQL 12.0 ou superior

### Web Server
- Apache 2.4
- Nginx 1.21 ou superior
- Microsoft IIS 10

## Elementos Implementados

### Novidades
- ✨ **docker-compose**: Agora você pode levantar um container docker com Joomla rodando, dispensando os passos de instalação manual. Veja mais detalhes em [Docker: Configuração do Joomla com Docker](#docker-configuração-do-joomla-com-docker).
- ✨ **Articles Newsflash**: Agora o módulo de últimas notícias tem o cabeçalho baseado na categoria, tornando dinâmica a criação do módulo.

### Features
- ✨ **mod_links**: Permite a associação de ícones acima dos textos usando Font Awesome. [Referência](https://www.w3schools.com/icons/fontawesome5_icons_communication.asp)
- 🔧 **mod_links**: Corrigido o problema de instalação do módulo.
- 🔥✨ **ids-joomla-eb**: Nova feature de temas personalizados (verde, azul, vermelho e amarelo).

## TODO LIST

- [X] pop-up: Criar módulo de pop-up.
- [X] Menu lateral: Criar estilo collapse (IN PROGRESS).
- [ ] Plugin: Criar plugin semelhante ao Tabs.
- [ ] Integração: Implementar funcionalidade com o Phoca Download.

## Componentes

- **com_content.article**: Visualização de artigos individuais.
- **com_content.category**: Visualização estilo _blog_ para categorias.
- **com_finder.search**: Visualização de resultados de busca.
- **com_tags.tag**: Visualização de lista de artigos com a _tag_ específica.
- **com_aniversariantes**: Gerencia o conteúdo de aniversariantes do mês apresentado no módulo _mod_aniversariantes_.

## Módulos

- **mod_articles_latest**: Visualização de artigos em texto (Últimas Notícias).
- **mod_articles_news**: Visualização de artigos com imagens (Destaques).
- **mod_banners**: Visualização de _banners_ estilo carrossel.
- **mod_breadcrumbs**: Visualização da trilha de navegação.
- **mod_finder**: Visualização do formulário de busca.
- **mod_menu**: Visualizações de menus em diversos _layouts_: Acesso Rápido, Cards, Mapa do Site, Menu Principal, Menu Principal (Área de Links) e Menu Principal (Área de Logos).
- **mod_links**: Cria uma seção com links e título personalizado.
- **mod_aniversariantes**: Apresenta as informações do componente _aniversariantes do mês_.

## Layouts

- **joomla.pagination**: Paginação utilizada para navegar em listas de itens.

Essas posições e layouts são configuráveis e seguem o padrão do Template Padrão Digital de Governo.

## Parâmetros

### Parâmetros de Estilo Configurados na Área "Avançado" do Tema

- **Largura**: Fixa ou Fluída. Deixa o conteúdo fixo ou expande para preencher todas as laterais da tela. [Referência](https://www.gov.br/ds/components/menu?tab=desenvolvedor)
- **Menu Principal**: Flutuante ou Empurrando. Quando flutuante, exibe o menu com elevação em relação ao conteúdo da página. Quando empurrando, o menu desloca o conteúdo lateralmente. [Referência](https://www.gov.br/ds/components/menu?tab=desenvolvedor)
- **Cor do Rodapé**: Escuro ou Claro. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)
- **Logo**: Marca exibida no cabeçalho. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Logo com Link?**: Habilita link na logo do cabeçalho, podendo direcionar para a página inicial ou endereço personalizado.
- **Logo (Rodapé)**: Marca exibida no rodapé. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)
- **Título**: Identifica o site, sistema ou aplicativo. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Subtítulo**: Descrição associada ao título da página. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Assinatura**: Subcategoria ou descrição relacionada à marca. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Cabeçalho do Menu Principal**: Opções para exibir logo e título, apenas logo ou apenas título. [Referência](https://www.gov.br/ds/components/header?tab=desenvolvedor)
- **Exibir Redes Sociais**: Bloco exibido no menu lateral e no rodapé. [Referência](https://www.gov.br/ds/components/menu?tab=desenvolvedor)
- **Informações Legais (Rodapé do Menu)**: Texto exibido no rodapé do menu. [Referência](https://www.gov.br/ds/components/menu?tab=desenvolvedor)
- **Componente Atendimento ao Cidadão**: Habilita o bloco "Atendimento ao Cidadão" com referências ao Fala.BR. [Referência](https://www.gov.br/governodigital/pt-br/legislacao/gov-br/gov_br_manual_de_diretrizes.pdf)
  - **Órgão SIORG**: Preenche automaticamente o órgão no Fala.BR. Lista disponível no [Siorg Cidadão](https://siorg.gov.br/siorg-cidadao-webapp/resources/app/consulta-estrutura.html).
- **Aviso de Cookies**: Exibe a barra de aviso sobre o uso de _cookies_. [Referência](https://www.gov.br/ds/components/cookiebar?tab=desenvolvedor)
  - **Mensagem sobre Cookies**: Texto exibido na barra de aviso. [Referência](https://www.gov.br/ds/components/cookiebar?tab=desenvolvedor)
  - **Botão Leia Mais**: Habilita botão com link para a política de _cookies_. [Referência](https://www.gov.br/ds/components/cookiebar?tab=desenvolvedor)
    - **Título do Botão Leia Mais**: Texto do botão secundário. [Referência](https://www.gov.br/ds/components/cookiebar?tab=desenvolvedor)
    - **Link do Botão Leia Mais**: Link do botão secundário. [Referência](https://www.gov.br/ds/components/cookiebar?tab=desenvolvedor)
  - **Título do Botão Ciente**: Texto do botão primário. [Referência](https://www.gov.br/ds/components/cookiebar?tab=desenvolvedor)
- **Exibir Logo Brasil**: Logo do Governo Federal exibida no rodapé (pode ser desativada em período de defeso eleitoral). [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)
  - **Logo Brasil**: Logo do Governo Federal, se necessário.
- **Exibir Logo Acesso à Informação**: Logo para acesso ao site Acesso à Informação. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)
- **Informações Legais**: Texto exibido no rodapé. [Referência](https://www.gov.br/ds/components/footer?tab=desenvolvedor)

## Posições

As posições de módulos disponíveis no template são as seguintes:

- **menuacesso**: Menu de Acesso, exibido no cabeçalho. É obrigatório o uso do layout "acessorapido" no módulo.
- **search**: Área para exibição do módulo Busca Inteligente (finder).
- **menu-body**: Menu Principal (Conteúdo). Utilize o layout "menuprincipal" para itens multiníveis e "menuprincipal-nivel1" para exibição de itens de nível 1. Ícones Font Awesome podem ser adicionados no campo "Classe do Menu".
- **menu-logos**: Menu Principal (Logos). Utilize o layout "logosmenu". O campo "Imagem do Link" deve ser preenchido.
- **menu-links**: Menu Principal (Links). Utilize o layout "linksmenu". Ícones podem ser adicionados no campo "Classe de ícones de link".
- **main-top**: Área para exibição de módulos no início da página, após o cabeçalho.
- **breadcrumbs**: Área para exibição do módulo de navegação estrutural (_breadcrumbs_).
- **content-top**: Área para exibição de módulos acima do conteúdo.
- **content-bottom**: Área para exibição de módulos abaixo do conteúdo.
- **main-bottom**: Área para exibição de módulos ao final da página, antes do rodapé.
- **menumapa**: Mapa do Site. Utilize o layout "mapadosite".
- **error-search**: Área para exibição do módulo de busca inteligente na página de erro. Utilize o layout "busca-erro".
- **debug**: Área para exibição de módulos quando a depuração está habilitada no Joomla.


## Instalação
### Baixe e Extraia o Projeto:

- Baixe este projeto em formato .zip pela interface ou no terminal através do comando:

curl -LJO "https://github.com/astatonn/ids-joomla-eb/archive/refs/heads/master.zip"



- Extraia os arquivos na pasta de sua escolha.
### Instale o template
- Acesse o painel de administrador do Joomla.
- Navegue até "Sistema" -> "Extensões" -> "Gerenciar" -> "Instalar".
- Selecione o arquivo .zip que você baixou e clique em "Enviar Arquivo e Instalar".

### Instale os Componentes e Módulos Individualmente
- Ainda em "Sistema" -> "Extensões" -> "Gerenciar" -> "Instalar", escolha a opção "Instalar de Pasta" (Install from Folder).
- Cole o caminho referente ao local onde você extraiu o projeto para cada um dos componentes e módulos.

#### Exemplo
- Para o componente com_aniversariantes:

/caminho/para/a/pasta/ids-joomla-eb/componentes/com_aniversariantes



- Para o módulo mod_aniversariantes:

/caminho/para/a/pasta/ids-joomla-eb/modules/mod_aniversariantes



- Para o módulo mod_links:

/caminho/para/a/pasta/ids-joomla-eb/modules/mod_links



*Certifique-se de substituir "/caminho/para/a/pasta" pelo caminho correto onde você extraiu os arquivos do projeto.*


## Docker: Configuração do Joomla com Docker 

### Requisitos

- [Docker Engine](https://docs.docker.com/engine/install/) ou [Docker Desktop](https://docs.docker.com/desktop/)
- [Docker Compose](https://docs.docker.com/compose/install/)

### Configuração

1.**Baixe o arquivo Docker Compose**  
   O arquivo docker-compose.yaml está disponível no repositório oficial do [Docker Hub Joomla](https://hub.docker.com/_/joomla). 

2.**Edite o arquivo docker-compose.yaml**  
   Abra o arquivo docker-compose.yaml e personalize as credenciais do banco de dados e do Joomla conforme necessário. Certifique-se de ajustar os seguintes parâmetros:

- Banco de Dados:

```yaml
     MYSQL_DATABASE: seu_nome_banco
     MYSQL_USER: seu_usuario
     MYSQL_PASSWORD: sua_senha
     MYSQL_ROOT_PASSWORD: sua_senha_root
```

- Joomla:

```yaml
     JOOMLA_DB_HOST: nome_do_servico_db
     JOOMLA_DB_NAME: seu_nome_banco
     JOOMLA_DB_USER: seu_usuario
     JOOMLA_DB_PASSWORD: sua_senha
```

3.**Execute o Docker Compose**  

   No diretório onde o arquivo docker-compose.yaml está localizado, execute o comando a seguir para iniciar os containers:

```bash
docker-compose up -d
```

Se desejar ver os logs de execução do joomla retire o `-d`

4.**Acesse o Joomla**

  Se estiver utilizando as portas padrão configuradas no docker-compose.yaml, o Joomla estará disponível em http://localhost:8080. Caso contrário, substitua localhost pelo seu endereço IP ou nome de domínio.

5.**Importar o template**

Não sera possível importar o template pelo painel de administrador do Joomla. Para isso, você deve copiar a pasta do template para o joomla. Para isso, execute o comando abaixo:

```bash
    docker cp ids-joomla-eb <id-do-seu-container>:/var/www/html/tmp
```

- Para saber o id do container, execute o comando abaixo:

```bash
    docker ps
```

- agora acesse `localhost:8080/administrator -> System -> Templates -> Site Templates -> Styles -> Configure como default o template IDS Gov...`

## Contribuições
Este espaço está aberto a contribuições da comunidade. Sinta-se livre para enviar _pull requests_ ou relatar falhas ou sugestões.

## Contribuidores

Agradecemos a todos que contribuíram para este projeto!
<table border="0">
  <tr>
    <td align="center">
        <a href="https://github.com/joao-pedro-rdo">
    <img src="https://avatars.githubusercontent.com/u/122635721?v=4" style="border-radius: 50%; border: 3px solid #4CAF50; height: 100px;" alt="João Pedro" />
    <br />
    <sub><b>João Pedro Ramos</b></sub>
    <br />
    <sub><b>Docker Container</b></sub>
  </a>
    </td>
    <td align="center">
       <a href="https://github.com/HenriqueMichelsVoicolesco">
    <img src="https://avatars.githubusercontent.com/u/50555545?v=4" style="border-radius: 50%; border: 3px solid #4CAF50; height: 100px;" alt="João Pedro" />
    <br />
    <sub><b>Henrique Michels Voicolesco</b></sub>
    <br />
    <sub><b>Módulo PopUp</b></sub>
  </a>
    </td>
         <td align="center">
       <a href="https://github.com/vieiranetodev">
    <img src="https://avatars.githubusercontent.com/u/147254493?v=4" style="border-radius: 50%; border: 3px solid #4CAF50; height: 100px;" alt="João Pedro" />
    <br />
    <sub><b>José Vieira Neto</b></sub>
    <br />
    <sub><b>Moderador Discord</b></sub>
  </a>
    </td>
  </tr>
</table>

</div>