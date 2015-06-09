# SisCoUrb
**Sistema de Colaboração Urbana**

O SisCoUrb é um meio fácil e rápido de informar a todos os cidadãos, órgãos públicos, e prestadores de serviços públicos sobre reparos, necessidades, obras de melhoria e problemas sociais.

##Sumário
* [Funcionalidades](#funcionalidades)
    * [Funcionalidades existentes](#funcionalidades-existentes)
    * [Funcionalidades futuras](#funcionalidades-futuras)
* [Telas do sistema](#telas-do-sistema)
    * [Mapa - Tela Inicial](#mapa---tela-inicial)
    * [Menu](#menu)
    * [Chamados](#chamados)
        * [Abrir chamado](#abrir-chamado)
        * [Visualizar chamado](#visualizar-chamado)
        * [Alterar status](#alterar-status)
        * [Adicionar comentário](#adicionar-comentário)
    * [Login](#login)
    * [Cadastro](#cadastro)
    * [Perfil](#perfil)
    * [Logout](#logout)

#Funcionalidades
Esta é uma lista das atuais funcionalidades e propostas para as próximas versões do sistema. Para ver detalhes de cada funcionalidade, clique no link que a acompanha.

## Funcionalidades existentes
Através do SisCoUrb é possível:
* Visualizar todos os chamados abertos em um mapa;
* Abrir novos chamados e acompanhar seu andamento;
* Enviar comentários e sugestões sobre o andamento da resolução de um problema;

## Funcionalidades futuras:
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

# Telas do sistema
Aqui encontra-se um resumo de utilização das telas do sistema:

## Mapa - Tela Inicial
O mapa é a nossa tela inicial, e pode ser acessado diretamente pelo [endereço principal](http://lcaung.com.br/siscourb/) do nosso site, ou no menu pelo nome do site:

No mapa temos uma visão geral dos chamados abertos ao nosso redor:
![Mapa geral](https://github.com/mihailov-vf/siscourb/wiki/img/tela_inicial.png)

Com ele podemos visualizar o andamento de um chamado existente:
![Visualizar um chamado](https://github.com/mihailov-vf/siscourb/wiki/img/tela_inicial_visualizar_chamado.png)

E [abrir](#abrir-chamado) nossos próprios chamados:
![Abrir chamado](https://github.com/mihailov-vf/siscourb/wiki/img/tela_inicial_registar_chamado.png)

***Nota:*** Para abrir novos chamados é necessário estar logado, caso já seja um usuário, ou realizar [cadastro](#cadastro) no sistema.

## Menu
No menu temos um acesso rápido as funcionalidades do sistema:

Menu do visitante:
![Menu do visitante](https://github.com/mihailov-vf/siscourb/wiki/img/menu.png)

Menu do usuário:
![Menu do usuário](https://github.com/mihailov-vf/siscourb/wiki/img/menu_logado.png)

## Chamados
![Aba chamados](https://github.com/mihailov-vf/siscourb/wiki/img/menu_chamados.png)

Na aba de chamados conseguimos visualizar uma lista dos chamados mais recentes do sistema.
![Lista de chamados](https://github.com/mihailov-vf/siscourb/wiki/img/tela_chamados_lista.png)

----------

![Aba meus chamados](https://github.com/mihailov-vf/siscourb/wiki/img/menu_meus_chamados.png)

Ou caso esteja logado, também conseguirá acessar uma lista de todos os seus chamados.
![Meus chamados](https://github.com/mihailov-vf/siscourb/wiki/img/tela_chamados_minha_lista.png)

### Abrir chamado

Quando clicamos em um ponto do mapa, podemos registrar um novo chamado:
![Abrir chamado](https://github.com/mihailov-vf/siscourb/wiki/img/tela_inicial_registar_chamado.png)

Basta selecionar o tipo de necessidade, descrever o caso e opcionalmente preencher o endereço completo para encontrar a localização.

### Visualizar chamado
Ao clicar em um chamado, seja na lista ou mapa, poderá ver o restante das informações, o andamento e os comentários dos usuários.
![Visualizar chamado](https://github.com/mihailov-vf/siscourb/wiki/img/tela_chamado_visualizar.png)

### Alterar status
Se perceber que uma necessidade ou um problema já foi atendido, ou um caso em que a solução não é satisfatória e o chamado precisa ser reaberto, você pode alterar o status de um chamado através desta tela.
![Alterar status](https://github.com/mihailov-vf/siscourb/wiki/img/tela_chamado_alterar_status.png)

Ao clicar, aparecerá uma tela para justificar a mudança do status com um título e a descrição da justificativa.
![Fechar chamado](https://github.com/mihailov-vf/siscourb/wiki/img/popup_chamado_fechar.png)

### Adicionar comentário
Ao visualizar um chamado você também pode deixar sua opinião através de um comentário.
![Postar comentário](https://github.com/mihailov-vf/siscourb/wiki/img/tela_chamado_comentario.png)

E preenchendo os campos título e descrição, você posta seu comentário.
![Formulário do comentário](https://github.com/mihailov-vf/siscourb/wiki/img/popup_comentario.png)

## Login
![Aba login](https://github.com/mihailov-vf/siscourb/wiki/img/menu_login.png)

Ao clicar na aba login do menu, você pode realizar o login no sistema com seu email de usuário e senha.
![Tela login](https://github.com/mihailov-vf/siscourb/wiki/img/tela_login.png)

## Cadastro
![Aba cadastro](https://github.com/mihailov-vf/siscourb/wiki/img/menu_cadastro.png)

Caso ainda não tenha se cadastrado, você pode acessar a aba cadastrar-se e preencher o formulário de cadastro:
![Cadastro de usuário](https://github.com/mihailov-vf/siscourb/wiki/img/tela_cadastro.png)

**Nota:** Para acessar todas as funcionalidades do sistema, é necessário realizar o cadastro de usuário.

## Perfil
![Aba perfil](https://github.com/mihailov-vf/siscourb/wiki/img/menu_perfil.png)

No perfil de usuário é possível visualizar e alterar os dados do usuário, como nome de exibição, email de contato e senha.

![Perfil de usuário](https://github.com/mihailov-vf/siscourb/wiki/img/tela_perfil.png)

![Editar Perfil](https://github.com/mihailov-vf/siscourb/wiki/img/tela_perfil_editar.png)

***Nota:*** Lembramos que o seu email também é usado como identificação de usuário. Ao mudar seu email também deve informar seu novo email ao logar no sistema.

## Logout

Para sair do sistema, basta clicar na aba logout do menu:
![Aba cadastro](https://github.com/mihailov-vf/siscourb/wiki/img/menu_logout.png)

