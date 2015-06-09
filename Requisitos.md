#Documentação de requisitos de software

##Projeto SisCoUrb

|Versão|   Data   |
|:----:|:--------:|
|v0.5.0|03/06/2015|

## Sumário
* [Introdução](#introdução)
* [Descrição geral](#descrição-geral)
* [Requisitos funcionais](#requisitos-funcionais)
    * [Visão geral](#visão-geral)
    * [Atores](#atores)
    * [Casos de uso](#casos-de-uso)
        * [Usuários](#usuários)
        * [Necessidades](#necessidades)
        * [Chamados](#chamados)
        * [Mapa](#mapa)
* [Requisitos não-funcionais](#requisitos-não-funcionais)
    * [Licença de software](#licença-de-software)
    * [Controle de versão](#controle-de-versão)
    * [Software - Backend](#software---backend)
        * [PHP](#php)
        * [Padrões de codificação](#padrões-de-codificação)
        * [Composer](#composer)
        * [Framework e bibliotecas](#framework-e-bibliotecas)
        * [Testes](#testes)
        * [Continuous Integration](#continuous-integration)
    * [Software - Frontend](#software---frontend)
        * [Usabilidade](#usabilidade)
        * [Tecnologias](#tecnologias)
    * [Servidor](#servidor)
        * [Hardware](#hardware)
        * [Software](#software)
        * [Banco de dados](#banco-de-dados)
    * [Cliente](#cliente)
        * [Hardware](#hardware-1)
        * [Software](#software-1)
        * [Compatibilidade](#compatibilidade)
* [Apêndices](#apêndices)
    * [Recomendações para padrões de codificação](#recomendações-para-padrões-de-codificação)
    * [Referências de bibliotecas](#referências-de-bibliotecas)

# Introdução
## Âmbito
O projeto SisCoUrb surge com o objetivo de possibilitar uma maior interação entre a 
população, órgãos públicos e empresas prestadoras de serviços públicos, por meio de um sistema de informação de problemas e necessidades nas cidades brasileiras.

Este projeto é apoiado pelo Laboratório de Computação Aplicada da Universidade Guarulhos e  submetido para avaliação de conclusão de curso do aluno Mihailov Vasilievic Filho.

## Objetivo
Este documento é destinado aos contribuidores do projeto e constitui-se do resultado do levantamento de requisitos do sistema SisCoUrb, os padrões estabelecido para o desenvolvimento, assim como os recursos necessários para atender o seu funcionamento.

## Estrutura
O documento é estruturado em seções temáticas, iniciando-se por esta introdução. 

Na seção seguinte a descrição geral do problema, seguido da proposta do projeto e suas funcionalidades.

Na seção Requisitos funcionais, serão descritos através de diagramas os elementos necessários para construção das funcionalidades propostas.

O próximo ponto é a explicitação das regras estabelecidas para o projeto, necessidades tecnológicas e recursos para a implantação do sistema na seção Requisitos não-funcionais.

Por fim encontra-se em apenso listas de links e materiais para o auxílio a compreensão dos padrões estabelecidos e do uso das tecnologias empregadas no projeto.

# Descrição geral
Em um país de vasta amplitude territorial e disparidade social como o Brasil, para se identificar os problemas de cada região, estado, cidade, ou as necessidades e anseios comuns dos cidadãos, se torna necessário um conhecimento detalhado dos anseios, e problemas encontrados pela população.

O SisCoUrb propõe estreitar os laços entre cidadãos, governantes, prestadores de serviços públicos, ONGs e grupos de moradores  através de uma plataforma de registro de chamados, onde o cidadão pode informar
 problemas e necessidades do local onde vive e acompanhar o andamento das medidas e resoluções tomadas.

O sistema poderá servir como uma fonte para cruzamento de dados em pesquisas principalmente do campo social, contribuindo também para a produção de conhecimento.

Essa maior comunicação entre todos os níveis e de todos os locais da sociedade brasileira, pode levar a identificação novos problemas e novas ideias a problemas antigos, maior interação entre os setores públicos e a população e qualidade nos serviços prestados. O resultado destas ações poderão contribuir para criar ondas de desenvolvimento em todas regiões do Brasil.

##Funcionalidades

O SisCoUrb terá a seguintes funcionalidades principais:

* Mapa:
	* Visualização de todos os chamados registrados através do mapa;
	* Busca de endereços;
	* Abrir um novo chamado;
	* Alterar status de um chamado (aberto ou fechado);
* Cadastro de Usuário:
	* Criar perfil no sistema;
	* Editar os dados de seu perfil;
* Chamados:
	* Listagem dos chamados abertos;
	* Listagem dos chamados criados pelo próprio usuário;
	* O usuário pode adicionar comentários sobre a situação do chamado;
	* Todos os visitantes terão acesso a lista completa de chamados e necessidades existentes;
	* Acesso a dados abertos com retorno em formato json;
* Necessidades
	* O usuário será capaz de cadastrar novas necessidades e problemas; [WIP - Próxima Release]
* Grupos:
	* Cadastro de grupos de apoio por usuários; [WIP - Próxima Release]
	* Cadastro de Organizações prestadoras de serviço; [WIP - Próxima Release]

##Restrições
O projeto sempre manterá sua característica de software aberto e livre, para sua ampliação, modificação e melhoria. Será oferecido como um serviço aberto (Open Service) e fonte de dados públicos (Open Data), de forma a abranger uma maior aplicabilidade de seu uso a pesquisa e em diversos ramos.

# Requisitos funcionais
## Visão geral
![Visão geral dos casos de uso](https://github.com/mihailov-vf/siscourb/wiki/img/UML/siscourb_uc_geral.png)

## Atores
* Participantes:
    * Guest: Um visitante é toda pessoa que acessa o sistema sem realizar o cadastro de usuário, obtendo acesso limitado às áreas livres do sistema;
    * User: Ao realizar o cadastro, o usuário tem acesso a todas as áreas livres e mais as áreas referentes ao seu perfil e pode realizar todas as ações que precisam confirmar a autenticação do usuário, mas não possuem restrição do sistema;
    * Manager: O organizador de um grupo ou organização, tem autorização de acesso a todas as áreas de um usuário e as referentes a gestão do seu grupo;
    * Admin: Nível de usuário com acesso a todas as áreas do sistema, com o objetivo de realizar reparos e a moderação.

* Serviços:
    * Geoprocessing: Serviço de fornecimento de dados geográficos e/ou imagens de satélite;
    * Auth (OAuth): Serviço de autenticação de usuário unificado para internet, como (OpenID, Google, Facebook)

## Casos de uso
### Usuários
![Usuários](https://github.com/mihailov-vf/siscourb/wiki/img/UML/siscourb_users_uc.png)

### Necessidades
![Necessidades](https://github.com/mihailov-vf/siscourb/wiki/img/UML/siscourb_issues_uc.png)

### Chamados
![Chamados](https://github.com/mihailov-vf/siscourb/wiki/img/UML/siscourb_tickets_uc.png)

### Mapa
![Mapa de chamados](https://github.com/mihailov-vf/siscourb/wiki/img/UML/siscourb_map_uc.png)

## Interação entre os módulos do sistema
![Diagrama de pacotes](https://github.com/mihailov-vf/siscourb/wiki/img/UML/siscourb_packages.png)

# Requisitos não-funcionais
## Licença de software
O projeto SisCoUrb é e sempre será um serviço livre, onde se aplicam as licenças GNU General Public License (GPLv3.0) ao código fonte, e dados abertos, sob a linceça Open Data Commons Open Database License (ODbL).

## Controle de versão
Para o controle de versão de código fonte e documentação será utilizado o sistema distribuido através da ferramenta GIT no serviço de armazenamento de código Github, visto que é amplamente conhecido e aceito pela comunidade de desenvolvedores web e conhecedores da linguagem PHP.

## Software - Backend
### PHP
O PHP sendo uma linguagem amplamente conhecida pela comunidade de desenvolvedores web, foi escolhida para a codificação do SisCoUrb.

Recomenda-se utilizar a versão mais recente do PHP para ter habilitado os recursos mais recentes da linguagem, como utilização de namespaces e traits, poder utilizar Frameworks e bibliotecas modernas, e melhor desempenho no processamento. No entanto a versão mínima aceita para funcionamento é a 5.4.

Extensões PHP necessárias:

* INTL: Biblioteca de localização/internacionalização;
* ACP(u): Biblioteca de cache padrão do PHP e melhoria de execução por opcache;
* JSON: Biblioteca de serialização json;

### Padrões de codificação
Neste projeto são adotados os seguintes padrões [PHP-FIG][FIG]:

* PSR-4 para os namespaces internos;
* PSR-0 para demais dependências;
* PSR-2 para estilo de código.

[FIG]: http://www.php-fig.org/

### Dependências
Para gerenciar as dependências do software será utilizada a ferramenta [composer](https://getcomposer.org/).

### Framework e bibliotecas
Será utilizado o Zend Framework 2 como base para construção do projeto, em conjunto com as seguintes bibliotecas e módulos ZF2:

* Doctrine: Biblioteca de mapeamento Objeto-relacional
* jmikola/geojson: Gerador de estrutura de dados Geojson
* Módulos ZF2:
    1. ZFTool: Gerador de código e estrutura, e diagnóstico de estabilidade do sistema;
    2. Zend Developer Tools: Ferramentas para auxiliar no debug do Framework;
    3. ZfcUser: Módulo de usuários;
    4. bjy-authorize: Módulo de controle de acesso.

### Testes
Para os teste de software, serão adotados os conceitos da metodologia TDD, realizando testes unitários e de integração.
Como proposta de utilização e pesquisa futuras, os conceitos da metodologia BDD, para testes funcionais e de aceitação, buscando a entrega de software com valor e qualidade.

* Para os testes unitários e de integração automatizados serão utilizadas as bibliotecas PHPUnit e Mockery;
* Para os testes funcionais e de aceitação automatizados fica a sugestão de utilizar a biblioteca Behat.

### Continuous Integration
Para poder aplicar os conceitos de Continuous Integration e garantir uma entrega contínua na evolução do software são necessárias ferramentas para automatização da construção do projeto, e execução de rotinas. Para tal, serão utilizadas as seguintes ferramentas

* A construção do projeto e execução de testes automatizados será realizada através do serviço [Travis CI][Travis];
* A avaliação e medição da qualidade do software pelos serviços [Scrutinizer][Scrutinizer], [Sensiolabs Insight][Sensiolabs] e [Coveralls][Coveralls], onde cada um aplica critérios distintos de avaliação (Qualidade geral do código e evolução de bugs/patches, e cobertura dos testes respectivamente);

[Travis]: https://travis-ci.org
[Scrutinizer]: https://scrutinizer-ci.com
[Coveralls]: https://coveralls.io
[Sensiolabs]: https://insight.sensiolabs.com/

### Banco de dados
Ao utilizar o Doctrine ORM, também utiliza-se a camada de abstração de banco de dados do Doctrine (DBAL), que possibilita uma flexibilidade na interação com bancos de dados tanto relacionais como NoSql ao trabalhar com Orientação a objetos, permitindo uma melhor separação dos conceitos de camada de modelo e persistência.

Isso possibilita que o sistema trabalhe em qualquer banco de dados suportado pelo Doctrine com pouco ou nenhum esforço de modificação no código fonte.

## Software - Frontend
### Usabilidade
* No que diz respeito as interfaces, deverão ter uma resposta rápida ao usuário e facilitar o acesso as informações dos chamados, contando com exibições clássicas em lista e resumo(cartões) e também a visualização geográfica em um mapa.
* O mapa será uma representação acessível dos chamados registrados, onde o usuário podera visualizar um resumo do andamento do chamado, alterar o status e acessar todas as informações e comentários.
### Tecnologias
* Bootstrap: Framework de desenvolvimento rápido de interfaces com design responsivo, e será utilizado para facilitar a criação das interfaces do sistema;
* JQuery: Manipulação DOM e requisições Ajax;
* Mustache: Template para as telas de poupup e diálogos com chamada javascript;
* Leaflet: Interação com serviços de geoprocessamento e interface para exibição de mapas;

## Servidor
### Hardware
A execução do sistema inicialmente não acarreta em grande utilização de processamento, podendo ser hospedado em um servidor físico ou virtual com configurações a exemplo: 
- Processador 2 GHz Dual Core
- HD com 2GB livres
- Memória RAM de 2 GB
- Acesso a internet

No entanto, com o crescimento de acessos e demanda de processamento é necessária uma reavaliação das necessidades de hardware.

### Software
* Sistema Operacional Linux, configurado para a utilização como servidor web apache;
* Módulo _"mod_rewrite"_ do apache habilitado;
* Configurações para utilização do PHP seguindo as necessidades citadas nos requisitos de [backend](#php).

### Banco de dados
No servidor podemos adaptar a qualquer software de SGBD compatível ao Doctrine com esforço mínimo, no entanto foi estipulado o uso do  MySQL, sendo comumente encontrado em diversos serviços de host de dados e facilmente instalado em um servidor local.

## Cliente
### Hardware
O sistema deverá ser acessível de qualquer dispositivo com acesso a internet.

### Software
SO: Linux/Windows/Mac/iOS atualizados com navegadores suportando HTML5, Javascript 1.5+, CSS 2+;

### Compatibilidade
* A API de geolocalização utilizada para navegadores em ambiente desktop não é compatível nos dispositivos móveis;
    * Necessita a criação de aplicativo móvel enquanto as APIs não sejam compatíveis;

# Melhorias Futuras
* Acesso via aplicativo (iOS/Android);
* Necessidades:
    * Adicionar novas categorias de necessidades por votação pública;
* Chamados:
    * Apoiar um chamado (Classificação de 1 a 5) para ranquear os chamados;
    * Resposta direta a comentários;
    * Classificação de comentários;
    * Compartilhamento em redes sociais;
* Grupos:
    * Criar grupos comunitários;
    * Criar eventos para ações comunitárias (Ex: Limpeza de parques, reparo de brinquedos, grupos de apoio);
    * Adotar um chamado (Aceitar o compromisso de atender a uma necessidade);
* Organizações:
    * Cadastro de Organizações (órgãos públicos e entitades prestadoras de serviços);
    * Comunicação com as Organizações;
* Usuário:
    * Maior customização do perfil;
    * Autenticação por serviços OAuth (Google, Facebook, Twitter);
    * Resumo de resultados dos meus chamados;
    * Notificações de mensagens e andamento dos chamados;

# Apêndices
## Recomendações para padrões de codificação
Links para referências de padrões de codificação e auxílio em alguns temas para melhores práticas de desenvolvimento:

* PHP: [PHP do jeito certo][PHP]
* JS: [Javascript The Right Way][JS]
* HTML: [Sugestões de padrão de código HTML][HTML]
* HTTP: [Referência de códigos HTTP][HTTP]

Utilizamos a notação Markdown para todos os textos de documentação:

* Markdown: [Site][MD] [Dicas][MD2]

Utilizamos o PlantUML para notação UML e geração de diagramas:

* PlantUML: [Site][PUML]
* Plugin para IDEs: [Eclipse][PUML2], [Netbeans][PUML3]

Para auxiliar a utilização do sistema de controle de versão GIT, seguem alguns links de apoio:

* GIT: [Git Book][GIT]
* Github: [Tutorial][GIT1]

[GIT]: https://git-scm.com/book/pt-br/v1
[GIT1]: https://guides.github.com/activities/hello-world/
[PHP]: http://br.phptherightway.com/
[JS]: http://jstherightway.org/
[HTML]: http://isobar-idev.github.io/code-standards/#_cross_browser_performance_strategy
[HTTP]: http://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml
[MD]: http://daringfireball.net/projects/markdown/
[MD2]: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
[PUML]: http://plantuml.sourceforge.net/
[PUML2]: http://plantuml.sourceforge.net/eclipse.html
[PUML3]: http://plugins.netbeans.org/plugin/49069/plantuml

## Referências de bibliotecas
Links para documentação e referências das principais bibliotecas utilizadas.

* PHP:
    1. Doctrine: [docs][P1]
        1. Doctrine ORM Module: [github][P1.1]
        2. Tutorial Doctrine e Zend Framework 2: [site][P1.2]
    2. Zend Framework 2: [docs][P2]
        1. ZFTool: [github][P2.1]
        2. Zend Developer Tools: [github][P2.2]
        3. ZfcUser: [github][P2.3]
        4. bjy-authorize: [github][P2.4]
    3. jmikola/geojson: [github][P3]
    4. PHPUnit: [docs][P4]
        1. Mockery: [docs][P4.1]

**Nota:** Verifique o arquivo [composer.json][1] para a lista completa de dependências.

[1]: https://github.com/mihailov-vf/siscourb/blob/master/composer.json

* CSS
    1. Bootstrap Framework: [site](http://getbootstrap.com/)
    2. Font Awesome: [Lista de ícones](http://fortawesome.github.io/Font-Awesome/icons/)

* Javascript:
    1. Jquery: [site][J1] [docs][J1D]
        1. Jquery UI: [site][J1.1] [docs][J1.1D]
    2. Mustache Template: [site][J2]
        1. Javascript docs: [github][J2.1]
    3. Leaflet: [site][J3]
        1. Referências: [docs][J3.1]
        2. Exemplos: [docs][J3.2]
    4. Leaflet Plugins: [site][J4]
        1. Marker cluster: [github][J4.1]
        3. Awesome markers: [github][J4.2]
        3. Geo search: [github][J4.3]

[P1]: http://doctrine-orm.readthedocs.org/en/latest/
[P1.1]: https://github.com/doctrine/DoctrineORMModule
[P1.2]: http://samminds.com/2012/07/a-blog-application-part-1-working-with-doctrine-2-in-zend-framework-2/

[P2]: http://framework.zend.com/manual/current/en/index.html
[P2.1]: https://github.com/zendframework/ZFTool/
[P2.2]: https://github.com/zendframework/ZendDeveloperTools
[P2.3]: https://github.com/ZF-Commons/ZfcUser
[P2.4]: https://github.com/bjyoungblood/BjyAuthorize

[P3]: https://github.com/jmikola/geojson/

[P4]: https://phpunit.de/documentation.html
[P4.1]: http://docs.mockery.io/en/latest/

[J1]: https://jquery.com/
[J1D]: https://api.jquery.com/
[J1.1]: http://jqueryui.com/
[J1.1D]: http://api.jqueryui.com/

[J2]: https://mustache.github.io/
[J2.1]: https://github.com/janl/mustache.js

[J3]: http://leafletjs.com/
[J3.1]: http://leafletjs.com/reference.html
[J3.2]: http://leafletjs.com/examples.html

[J4]: http://leafletjs.com/plugins.html
[J4.1]: https://github.com/Leaflet/Leaflet.markercluster
[J4.2]: https://github.com/lvoogdt/Leaflet.awesome-markers
[J4.3]: https://github.com/smeijer/L.GeoSearch

