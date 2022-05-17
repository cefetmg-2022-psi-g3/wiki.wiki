# Interface de usuário Página Inicial

## Leiaute sugerido
<img src=https://github.com/cefetmg-2022-psi-g3/wiki/blob/main/BandAPP-1.png width="300px">

# Campos

| # | Nome | Descrição | Valores válidos | Tipo | Restrições |
| --- | ------------- |-------------| :-----:|:-------------:| --- |
| 1 | Valor | Quantidade de dinheiro disponível | Caracteres numéricos | Racional | Não se aplica |
| 2 | Alterar | Adiciona ou transfere o saldo do usuário | Caracteres numéricos | Racional | Valores negativos |
| 3 | Remover | Reduz salário | Caracteres numéricos | Racional | Valores positivos |
# Comandos 

| # | Nome | Ação | Restrições |
| --- |:-------------:| --- | --- |
| 1 | Perfil | Abrir a interface do perfil | Usuário estar logado |
| 2 | Configurações | Abre o menu de configurações | Não se aplica |
| 3 | Modificar | Altera o saldo | Usuário estar logado |
| 4 | Reduzir | Reduz o saldo | Usuário estar logado |
| 5 | Cardápio | Abre a interface dos cardápios | Usuário estar logado |
| 6 | Saldo | Abre a interface do saldo | Usuário estar logado |
| 7 | Avaliação | Abre a interface de avaliação | Usuário estar logado |

# Interface de usuário Página de Avaliação

## Leiaute Sugerido
<img src=https://github.com/cefetmg-2022-psi-g3/wiki/blob/main/Untitled%20(2)-1.png width="300px">

# Campos

| # | Nome | Descrição | Valores válidos | Tipo | Restrições |
| --- | ------------- |-------------| :-----:|:-------------:| --- |
| 1 | Comentário | Espaço destinado à comentários | Caracteres alfanuméricos | Texto | Máximo 200 caracteres |
# Comandos 

| # | Nome | Ação | Restrições |
| --- |:-------------:| --- | --- |
| 1 | Perfil | Abrir a interface do perfil | Usuário estar logado |
| 2 | Configurações | Abre o menu de configurações | Não se aplica |
| 3 | Cardápio | Abre a interface dos cardápios | Usuário estar logado |
| 4 | Saldo | Abre a interface do saldo | Usuário estar logado |
| 5 | Avaliação | Abre a interface de avaliação | Usuário estar logado |
| 6 | Enviar | Envia o comentário do usuário | Campo comentário não ultrapassar 200 caracteres |

# Interface de usuário Página do Cardápio

## Leiaute Sugerido
<img src=https://github.com/cefetmg-2022-psi-g3/wiki/blob/main/Untitled%20(1)-1.png width="300px">

# Campos

| # | Nome | Descrição | Valores válidos | Tipo | Restrições |
| --- | ------------- |-------------| :-----:|:-------------:| --- |
| 1 | Menu | Exibe qual a comida do dia | Caracteres alfanuméricos | Texto | Não se aplica |
# Comandos 

| # | Nome | Ação | Restrições |
| --- |:-------------:| --- | --- |
| 1 | Perfil | Abrir a interface do perfil | Usuário estar logado |
| 2 | Configurações | Abre o menu de configurações | Não se aplica |
| 3 | Cardápio | Abre a interface dos cardápios | Usuário estar logado |
| 4 | Saldo | Abre a interface do saldo | Usuário estar logado |
| 5 | Avaliação | Abre a interface de avaliação | Usuário estar logado |
| 6 | cardAnterior | Exibe cardápio do dia anterior | Usuário estar logado |
| 7 | cardPróximo | Exibe cardápio do próximo dia | Usuário estar logado |