# Detalhamento dos Requisitos Funcionais

## Diagrama de Casos de Uso (Diagrama de Contexto)
> Adicionar imagens dos diagramas neste espaço.

## Descrição em Alto Nível dos Casos de Uso

| # | Código e Nome | Descrição |
| - | ------------- | --------- |
| 1 | CSU01 - Modificar Saldo | Modifica o Saldo |
| 2 | CSU02 - Cadastrar Conta | Cadastra a conta de um novo usuário |
| 3 | CSU03 - Ver Cardápio | Mostra os cardápios dos campus de BH |
| 4 | CSU04 - Adicionar Avaliação | Adiciona uma avaliação para o prato do dia |

## Detalhamento Essencial do Casos de uso *Modificar Saldo*
> Precondições:
>* Possuir o aplicativo instalado 
>* Possuir uma conta logada.

> Fluxo Normal:
>* 1 - O usuário abre o aplicativo;
>* 2 - O usuário acessa a tela inicial;
>* 3 - O usuário interage com o botão de “Modificar Saldo”;
>* 4 - O usuário digita o valor desejado;
>* 5 - O sistema salva o novo saldo.

> Extensões:
>* 2a - O usuário não está logado, o sistema vai pedir para criar/logar em uma conta;
>* 4a - O usuário digita valores negativos, o sistema pede um valor válido.

## Detalhamento Essencial do Casos de uso *Cadastrar Conta*
> Precondições:
>* Possuir o aplicativo instalado 

> Fluxo Normal:
>* 1 - O usuário abre o aplicativo;
>* 2 - O usuário acessa a tela de cadastro;
>* 3 - O usuário insere as informações necessárias;
>* 4 - O sistema efetua o cadastro.

> Extensões:
>* 3a - Informações incoerentes ou incorretas, solicitar novas informações;
>* 4a - O usuário já possui uma conta, solicitar o login.

## Detalhamento Essencial do Casos de uso *Ver Cardápio*
> Precondições:
>* Possuir o aplicativo instalado 

> Fluxo Normal:
>* 1 - O usuário abre o aplicativo;
>* 2 - O usuário acessa a tela inicial;
>* 3 - O usuário interage com o botão de “Ver Cardápio”;
>* 4 - O sistema mostra os cardápios dos campus de BH.

> Extensões:
>* 2a - O usuário não está logado, o sistema vai pedir para criar/logar
em uma conta;

## Detalhamento Essencial do Casos de uso *Adicionar Avaliação*
> Precondições:
>* Possuir o aplicativo instalado 
>* Possuir uma conta logada

> Fluxo Normal:
>* 1 - O usuário abre o aplicativo;
>* 2 - O usuário acessa a interface de avaliações;
>* 3 - O usuário avalia em quantidades de estrelas;
>* 4 - O usuário interage com o campo de texto;
>* 5 - O usuário escreve uma avaliação.
>* 6- O sistema salva a avaliação

> Extensões:
>* 2a - O usuário não está logado, o sistema vai pedir para criar/logar
em uma conta;
>* 5a - Se o usuário digita mais de 500 caracteres, o sistema não
permite mais dígitos.