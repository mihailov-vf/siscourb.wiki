## Sumário
* Visão geral
* Requisitos funcionais
    * Usuários
    * Necessidades
    * Chamados
* Requisitos não-funcionais
    * Licença de software
    * Software - Backend
        * PHP
        * Padrões de codificação
        * Composer
        * Framework e bibliotecas
        * Testes
        * Continuous Integration
        * Banco de dados (Necessidades, possibilidades)
    * Software - Frontend
        * JQuery
        * Mustache template
        * Leaflet
    * Servidor
        * Hardware
        * Software
    * Cliente
        * Hardware
        * Software
        * Compatibilidade
* Apêndices
    * Recomendações para padrões de codificação
    * Referências de bibliotecas

# Visão geral

# Requisitos funcionais
## Usuários
## Necessidades
## Chamados

# Requisitos não-funcionais
## Licença de software

## Software - Backend
### PHP
### Padrões de codificação
### Composer
### Framework e bibliotecas
### Testes
### Continuous Integration
### Banco de dados (Necessidades, possibilidades)

## Software - Frontend
### JQuery
### Mustache template
### Leaflet

## Servidor
### Hardware
### Software
### Banco de dados (Necessidades, possibilidades)

## Cliente
### Hardware
Deverá ser acessível de qualquer dispositivo com acesso a internet.
### Software
SO: Linux/Windows/Mac/iOS atualizados com navegadores suportando HTML5, Javascript 1.8+, CSS 2+;
### Compatibilidade
- API de geolocalização utilizada para navegadores em ambiente desktop não é compatível nos dispositivos móveis;
    - Necessita a criação de aplicativo móvel enquanto as APIs não sejam compatíveis;

# Apêndices
## Recomendações para padrões de codificação
http://br.phptherightway.com/

http://jstherightway.org/

http://isobar-idev.github.io/code-standards/#_cross_browser_performance_strategy

http://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml

https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

## Referências de bibliotecas
Links para documentação e referências das principais bibliotecas utilizadas.

* PHP:
    1. Doctrine: [site][P1]
        1. Doctrine ORM Module: [github][P1.1]
    2. Zend Framework 2: [site][P2]
        1. ZFTool: [github][P2.1]
        2. Zend Developer Tools: [github][P2.2]
        3. ZfcUser: [github][P2.3]
        4. bjy-authorize: [github][P2.4]
    3. jmikola/geojson: [github][P3]
    4. PHPUnit: [site][P4]
        1. Mockery: [site][P4.1]

**Nota:** Verifique o arquivo composer.json para a lista completa de dependências.

* Javascript:
    1. Jquery: [site][J1]
        1. Jquery UI: [site][J1.1]
    2. Mustache Template: [site][J2]
    3. Leaflet: [site][J3]
    4. Leaflet Plugins: [site][J4]
        1. [github][J4.1]
        3. [github][J4.2]
        3. [github][J4.3]

[P1]: http://doctrine-orm.readthedocs.org/en/latest/
[P1.1]: http://doctrine-orm.readthedocs.org/en/latest/

[P2]: http://doctrine-orm.readthedocs.org/en/latest/
[P2.1]: http://doctrine-orm.readthedocs.org/en/latest/
[P2.2]: http://doctrine-orm.readthedocs.org/en/latest/
[P2.3]: http://doctrine-orm.readthedocs.org/en/latest/
[P2.4]: http://doctrine-orm.readthedocs.org/en/latest/

[P3]: http://doctrine-orm.readthedocs.org/en/latest/

[P4]: http://doctrine-orm.readthedocs.org/en/latest/
[P4.1]: http://doctrine-orm.readthedocs.org/en/latest/

[J1]: http://doctrine-orm.readthedocs.org/en/latest/
[J1.1]: http://doctrine-orm.readthedocs.org/en/latest/

[J2]: http://doctrine-orm.readthedocs.org/en/latest/

[J3]: http://doctrine-orm.readthedocs.org/en/latest/

[J4]: http://doctrine-orm.readthedocs.org/en/latest/
[J4.1]: http://doctrine-orm.readthedocs.org/en/latest/
[J4.2]: http://doctrine-orm.readthedocs.org/en/latest/
[J4.3]: http://doctrine-orm.readthedocs.org/en/latest/

