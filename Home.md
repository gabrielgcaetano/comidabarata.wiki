![](https://github.com/gabrielgcaetano/comidabarata/blob/master/34-SENAC.jpg)

# ComidaBarata.com

O Projeto Voltado para Sustentabilidade.

#### Orientando

Gabriel Goulart Caetano

Email - gabriel.goulartcaetano@gmail.com

#### Orientador Informal

Prof. Me. Angelo Gonçalves Luz


### 1.	Motivação/Justificativa

Hoje o Brasil desperdiça cerca de 41 mil toneladas de alimentos próprios para consumo, com esses números ele ocupa um dos  lugares no Top 10 dos países que mais desperdiçam comida, segundo a Embrapa, o Brasil estima-se que 46% dessa perda se da conta pelo transporte, venda e consumo. Com base nisso pretende-se criar um local onde as empresas desde grandes corporações ou ate mesmo fruteiras, padarias, mini mercados e trabalhadores rurais possam anunciar seus produtos que em breve ira virar desperdício tanto por estar perto dos últimos dias de validade ou no caso de frutas e legumes por não estarem bonitos e apetitosos.

### 2.	Objetivos
Nesta seção será abordar os objetivos Gerais e Específicos do sistema.

#### 2.1. Objetivo Geral

O sistema irá realizar a comercialização de produtos alimentícios prestes a perder a validade.

#### 2.2. Objetivos Específicos
- Fazer o levantamento de Requisitos Funcionais e Não Funcionais
- Desenvolver diagrama de E R
- Desenvolver diagrama de Caso de Uso
- Desenvolver Banco de Dados
- Escolher o Layout do sistema Web
- Aprimorar os conhecimentos das linguagens de programação web
- Desenvolver uma área administrativa
- Desenvolver uma área de clientes
- Reunião com representantes de empresas
- Realizar testes das funcionalidades implementadas Web
- Realizar testes de responsividade em dispositivos móvel
- Implantar a aplicação em uma empresa

### 3. Levantamento de Requisitos Funcionais e Não Funcionais

Neste tópico iremos abordar os requisitos funcionais e não funcionais do sistema.

#### 3.1. Levantamento de Requisitos Funcionais

- RF 01 - O sistema permitirá usuário se cadastrar.
- RF 02 - O sistema permitirá o usuário alterar suas informações de perfil
- RF 03 - O usuário poderá pesquisar ofertas por nome e categoria do produto
- RF 04 – O usuário jurídico poderá anunciar produtos
- RF 05 - O usuário jurídico poderá destacar anúncios
- RF 06 - O sistema emitirá comprovante de compra
- RF 07 - O usuário físico poderá denunciar um anúncio 
- RF 08 - O anúncio ira informar as visualizações totais do conteúdo 
- RF 09 - A aplicação deverá gerar relatório de vendas mensais
- RF 10 - A aplicação deverá gerar relatório de todos anúncios ativos
- RF 11 - A aplicação terá um gráfico de produtos salvos x perdidos
- RF 12 - O usuário poderá ver o histórico de compras
- RF 13 - O sistema terá um "desperdisometro"
- RF 14 – O usuário terá a opção de desativar a conta
- RF 15 - O usuário fara uma avaliação da compra

#### 3.2. Requisitos Não-Funcionais

- RNF 01 - Deve ser executado em um servidor web e estar hospedado em um provedor de sites
- RNF 02 - O sistema será responsivo para ser utilizado em notebooks, tablets, iPad, smartphones
- RNF 03 - O custo inicial para colocar a aplicação em funcionamento deve ser baixo
- RNF 04 - Deve ser usado um banco de dados gratuito
- RNF 05 - Todas as exclusões realizadas no sistema devem ocorrer de forma aparente, isto é, nada deve ser realmente removida do banco de dados
- RNF 06 - A aplicação deve ser de fácil utilização
- RNF 07 - O sistema ira cobrar uma porcentagem do valor da venda a empresa
- RNF 08 - O sistema irá cobrar uma porcentagem extra dos anuncios destacados em caso de venda
- RNF 09 - Para acessar a aplicação será necessário o login no sistema por um usuário e senha
- RNF 10 - O sistema permitirá o cadastro de pessoas físicas e jurídicas
- RNF 11 - A aplicação será desenvolvida em MVC


### 4. Tecnologias Utilizadas

- HTML5
- CSS 3
- JavaScript
- PHP
- Banco de dados MySQL
- FrameWork CodeIgniter
- FrameWork BootStrap

### 5. Sistemas Semelhantes

## FlashFood
É um App desenvolvido no Canadá, visa combater o desperdício, o App é gratuito ele permite que as empresas coloquem uma foto da comida oferecendo descontos de pelo menos 50% mas lembrando o produto tem que estar na validade, o usuário do App poderá receber notificações, após dar o “match” é possível reservar o alimento pagando diretamente pelo App com cartão de credito.

### 6. Diagrama ER

![](https://github.com/gabrielgcaetano/comidabarata/blob/master/wiki/diagramaER.png)

### 7. Diagrama Caso de Uso

![](https://github.com/gabrielgcaetano/comidabarata/blob/master/wiki/Diagrama_Casos_de_Uso_comidabarata.png)

### 8.	Cronograma

|                                          | MAR | ABR | MAI | JUN | JUL | AGO | SET | OUT | NOV | DEZ |
|:------------------------------------------:|:-----:|:-----:|:------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| Fazer o Levantamento de requisitos       |  V  |     |      |     |     |     |     |     |     |     |
| Fazer o Levantamento de Funcionalidades  |  V  |  V  |   V  |     |     |     |     |     |     |     |
| Estudar e Definir tecnologias do projeto |     |  V  |   V  |  O  |  X  |     |     |     |     |     |
| Gerar diagramas de   classe ou ER        |     |  V  |   V  |     |     |     |     |     |     |     |
| Gerar diagramas de   caso de uso         |     |  V  |   V  |     |     |     |     |     |     |     |
| Desenvolver área administrativa          |     |     |      |     |     |  X  |  X  |     |     |     |
| Desenvolver área cliente                 |     |     |      |     |     |  X  |  X  |     |     |     |
| Reunião com representante da empresa     |     |     |      |     |     |  X  |  X  |     |     |     |
| Desenvolver relatório de venda mensal    |     |     |      |     |     |     |  X  |     |     |     |
| Desenvolver relatório de anúncios ativos |     |     |      |     |     |     |     |  X  |     |     |
| Desenvolver gráfico salvo x perdido      |     |     |      |     |     |     |     |     |  X  |     |
| Desenvolver denúncia de conteúdo         |     |     |      |     |     |     |     |  X  |     |     |
| Implantação da aplicação                 |     |     |      |     |     |     |     |  X  |  X  |     |
| Modelar banco   de dados                 |     |  V  |   V  |     |     |     |     |     |     |     |
| Elaborar relatório final                 |     |  V  |   V  |  O  |     |     |     |     |     |     |
| Elaborar artigo                          |     |     |      |     |     |  X  |  X  |  X  |     |     |
| Testar funcionalidades e responsividade  |     |     |      |     |     |     |  X  |  X  |  X  |  X  |

Legenda: (v) realizado (X) a ser realizado (*) atrasado ou (O) em andamento

### 9. Referências

[Agencia Brasil] Elaine Patricia Cruz – Repórter da Agência Brasil Disponível em: http://agenciabrasil.ebc.com.br/economia/noticia/2016-06/brasil-desperdica-40-mil-toneladas-de-alimento-por-dia-diz-entidade.  Acesso em: 12/03/2017.

[Uol Notícias] Alan Bojanic  Disponível em: https://noticias.uol.com.br/opiniao/coluna/2014/05/06/enquanto-milhoes-passam-fome-13-bi-de-toneladas-de-comida-e-desperdicado .  Acesso em: 12/03/2017.

[Olhar Digital] Renato Santino  Disponível em: https://olhardigital.uol.com.br/noticia/app-tenta-acabar-com-a-fome-no-mundo-e-evitar-desperdicio-de-comida/59146 .  Acesso em: 13/04/2017.

[Flash Food] FLASHFOOD INC Disponível em: http://flashfood.com/ .  Acesso em: 24/04/2017.

