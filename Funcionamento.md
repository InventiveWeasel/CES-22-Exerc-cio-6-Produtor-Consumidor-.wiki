Para a aplicação, temos 3 classes:

- Buffer: Armazena a produção. Possui os métodos "get" (utilizado para que o consumidor retire o produto do buffer) e "put" (utilizado para os produtores colocarem a produção no buffer). Os métodos "get" e "push" são sincronizados e organizam o acesso à instância da classe Buffer.

- Produtor: Produz e coloca no buffer através de uma thread. A produção encontra-se em um arquivo de texto "Producao1.txt".

- Consumidor: Consome o que está no buffer (se não estiver vazio); caso esteja vazio, o consumidor irá esperar pela produção. Isto é feito através de uma thread.

A sequência do que acontece no buffer é escrita no console.