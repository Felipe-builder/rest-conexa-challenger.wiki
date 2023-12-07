# Configuração do Redis para Revogação de Tokens
Para garantir a funcionalidade de revogação de tokens em nosso projeto, é necessário configurar um serviço Redis. O Redis será usado para armazenar informações sobre tokens revogados e associações entre AccessToken e RefreshToken.

## Pré-requisitos
Certifique-se de que o Docker esteja instalado em seu sistema. Caso não tenha o Docker instalado, você pode baixá-lo aqui.

## Subindo o Serviço Redis
Execute o seguinte comando para iniciar um contêiner Docker Redis:


```bash
docker run -d --name redis_container_conexa -p 6379:6379 --restart always redis:latest
```
  * **`-d:`** Executa o contêiner em segundo plano.
  * **`--name redis_container_conexa:`** Define o nome do contêiner para "redis_container_conexa".
  * **`-p 6379:6379:`** Mapeia a porta 6379 do contêiner para a porta 6379 do host.
  * **`--restart always:`** Garante que o contêiner seja reiniciado automaticamente em caso de falha.
redis:latest: Usa a imagem mais recente do Redis disponível no Docker Hub.
## Verificando se o Serviço está em Execução
Para verificar se o serviço Redis está em execução, você pode usar o seguinte comando:

```bash
docker ps
```
Se o serviço estiver em execução, você verá uma entrada para o contêiner Redis.

Agora, o Redis está configurado e pronto para ser usado pelo seu projeto para a revogação de tokens.

