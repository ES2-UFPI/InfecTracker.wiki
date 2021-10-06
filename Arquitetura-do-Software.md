# Visão Geral
A arquitetura escolhida para a aplicação será uma arquitetura de camadas, por tornar mais simples a implementação e testes dos componentes, também não há uma preocupação com a realização de múltiplos delploys da aplicação, ou com a performance da aplicação (pela natureza do projeto), que são dois pontos fracos da arquitetura em camadas. Foram escolhidas 3 camadas fechadas para a arquitetura, fundindo as camadas de negócio e a de persistência, com a camada de apresentação sendo a mais externa e a camada de database a mais interna.

<img src="https://github.com/ES2-UFPI/InfecTracker/blob/main/wiki_images/Diagrama%20camadas.png" width="650"/>

A camada de apresentação será a de interação do usuário com a aplicação, com ela, ele poderá executar as operações de consulta e notificação de contágio.

A camada da API será responsável pela comunicação da camada de apresentação e do banco de dados e pelo processamento de qualquer informação. Também será por ela que, dado consentimento do usuário através da camada de apresentação, serão coletadas as localizações de todas as fotos dos usuários nos últimos 7 dias.

A camada de database armazenará as localizações e as informações das contas de todos os usuários.

# Detalhamento dos módulos
## Camada de apresentação
A camada de apresentação terá módulos de comunicação com o usuário, e módulos de comunicação com a API.

Comunicação com o usuário: serão os módulos de interface gráfica mobile para interação do usuário com a aplicação, ela apresenta, recebe inputs do usuário e devolve resultado para o usuário.

Comunicação com a API: serão módulos responsáveis pela comunicação com a camada de API da aplicação, ela recebe dados coletados pelos módulos de comunicação com o usuário e também repassa respostas da API a eles.

## Camada da API
A camada da API ficará dividida em 3 grupos de módulos diferentes, responsáveis pela comunicação com a camada de apresentação, responsável pela comunicação com o banco de dados, e responsável por todas as operações de negócio. A API ficará hospedada em um servidor remoto.

requisição/resposta: Módulos que se encarregarão de receber requisições vindas da camada de apresentação e as repassa para os outros módulos desta camada ou repassa respostas destes módulos para a camada de apresentação.

Processamento: Módulos que farão processamento de quaisquer dados antes de enviá-los para a camada de apresentação ou camada de database.

Acesso aos dados: Serão os módulos correspondentes a comunicação com a camada de database. Eles realizarão leitura e escrita com o banco. 

## Camada de database
O banco de dados da aplicação será o banco opensource mariadb. O banco será hospedado em um servidor remoto.


# Diagrama de implantação

<img src="https://github.com/ES2-UFPI/InfecTracker/blob/main/wiki_images/Diagrama%20de%20Implanta%C3%A7%C3%A3o.png" width="1050"/>

# Definição tecnológica
Por rodar em smartphones, a tecnologia usada para interação com usuário será ReactJS, para a comunicação com o servidor e compor a API, será usada NodeJS, e o Banco de Dados a ser usado será MariaDB, uma fork opensource do banco mais conhecido MySQL.

