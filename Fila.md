# Criar fila na live da Twitch

Para criar filas na Twitch iremos utilizar o [StreamElements](https://streamelements.com/) e o [Fyre API](https://thefyrewire.com/docs/api/)

## Requisitos para este tutorial

- Ter um canal no Twitch
- Ter uma conta do StreamElements criada
- Ter o bot do StreamElements já configurado no seu canal


## Preparando sua fila

O primeiro passo pode ser feito acessando o link seguinte <https://thefyrewire.com/kappa/queue/setup>, este link te levará para a pagina onde será criado seu Token para utilizar a API responsável por gerenciar a fila, como pode ser visto na imagem abaixo. Assim que entrar no link clique em "Get Started"

![image](https://user-images.githubusercontent.com/16533201/181612244-0d5e1113-cdc7-4dad-b73a-b5d861318954.png)

Assim que clicar em "Get Started" seu token já será gerado e você terá acesso as informações necessárias para criar os comandos das filas

![image](https://user-images.githubusercontent.com/16533201/181612678-8a3982c6-71ec-4e0e-a6e1-a84afda143cf.png)

A informação censurada é sensível e não deve ser exposta para outras pessoas, pois isso torna possível outros canais manipularem suas filas.

## Criando os comandos

Para criar os comandos da filam, é precisso acessar o Dashboard do StreamElements em seguida Bot do Chat -> Comandos do Chat -> Comandos Personalizados

![image](https://user-images.githubusercontent.com/16533201/181613138-8f885f70-f15a-47a6-9ade-f94fdc60de4d.png)


Estando nesta tela clique em Adicionar Novo Comando, a seguinte janela será aberta, defina um nome para o comando e em resposta cole o código fornecido pela Fyre APi

![image](https://user-images.githubusercontent.com/16533201/181613495-5a03b773-a633-4ed5-87f1-0a414302ce33.png)


![image](https://user-images.githubusercontent.com/16533201/181613643-60cce9b7-901e-4474-aa94-14783ab4c4b1.png)

![image](https://user-images.githubusercontent.com/16533201/181613835-2f34d37a-3aad-4985-8c24-def7c6fd5e41.png)


## Tabela de Sugestão de nomes para os comandos e exemplos

|Comando| Nível de Usuário| Resposta |
| --- | --- | --- |

- abrirfila | Moderador | `$(customapi.https://api.thefyrewire.com/twitch/queue/queue/<seu-token-aqui>/open?query=$(queryencode $(1:)|null))`
- fecharfila | Moderador | `$(customapi.https://api.thefyrewire.com/twitch/queue/queue/<seu-token-aqui>/close?query=$(queryencode $(1:)|null))`
- remover | Moderador | `$(customapi.https://api.thefyrewire.com/twitch/queue/queue/<seu-token-aqui>/remove?query=$(queryencode $(1:)|null))`
- queue | Moderador | `$(customapi.https://api.thefyrewire.com/twitch/queue/queue/<seu-token-aqui>/$(1)?query=$(queryencode $(2:)|null))`
- fila| Todos | `$(customapi.https://api.thefyrewire.com/twitch/queue/position/<seu-token-aqui>/$(sender)?query=$(queryencode 20|null))`
- posicao | Todos | `$(customapi.https://api.thefyrewire.com/twitch/queue/position/<seu-token-aqui>/$(sender)?query=$(queryencode $(1:)|null))`
- jogar | Todos| `$(customapi.https://api.thefyrewire.com/twitch/queue/join/<seu-token-aqui>/$(sender)?query=$(queryencode $(1:)|null))`
- jogarsub| Inscrito| `$(customapi.https://api.thefyrewire.com/twitch/queue/join/<seu-token-aqui>/$(sender)?query=$(queryencode $(1:)|null)&priority=true)`




