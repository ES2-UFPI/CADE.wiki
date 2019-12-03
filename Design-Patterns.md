## Proxy

### Modelo
![Proxy diagram](https://sourcemaking.com/files/v2/content/patterns/Proxy_example1.png)

### Detalhes
A classe de serviço **Storage** é responsável por salvar e carregar objetos localmente no aparelho celular.

Entendeu-se que esse tipo de "storage" é despendioso quando comparado com a manuntenção dos objetos em memória, o que nos levou a criar um proxy para a classe de modo que toda vez que a aplicação requisitasse um save ou load, o proxy se encarregaria de decidir se de fato é necessário essa operação ou se os objetos serão apenas mantidos em memória.

### Diagrama
![Proxy Diagram](http://yuml.me/ef3515dd.png)

## Singleton

### Modelo
![Singleton diagram](https://sourcemaking.com/files/v2/content/patterns/singleton1.png)

### Detalhes
Decidiu-se criar uma classe que encapsule o acesso a lista de categorias utilizadas na criação de anúncios e perfis.

### Diagrama
![Proxy Diagram](http://yuml.me/0aea067e.png)