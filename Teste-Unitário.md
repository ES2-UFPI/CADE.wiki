## Testes no Ionic

Os arquivos de teste são delimitados pela extensão "**spec.ts**". Todos os componentes e serviços gerados pelo Ionic CLI possuem um arquivo com essa extensão. Esses arquivos vem com uma checagem de criação do componente por padrão.

Estes testes padrões foram alterados de modo a se ter um MOCK das dependências o que permite a execução do mesmo, bem como fornece base para a criação dos futuros.

As cláusulas "**Describe**" constroem o ambiente de teste as cláusulas "**It**" e "**expect**" testam de fato algo.

A cada uma destas cláusulas, está ligada uma string que representa em texto sobre o que é o teste.

## Testes Realizados

No total 18 testes são executados pelo Travis CI, estão a seguir localizados:

### Apenas Testes Padrões alterados
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/anuncios-vistos.service.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/app.component.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/perfil.service.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/storage.service.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/cad-anun/cad-anun.page.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/cadastro-anuncio/cadastro-anuncio.page.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/cadastro-perfil/cadastro-perfil.page.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/home/home.service.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/home/home.page.spec.ts
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/portal-anunciante/portal-anunciante.page.spec.ts


### Testes Padrões + Testes implementados
Foram construídos alguns testes para os métodos checkViewed() e findByPerfilAndLocation()
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/anuncio.service.spec.ts

Foi construído um teste para o método distance()
* https://github.com/ES2-UFPI/CADE/blob/dev/src/app/geolocation.service.spec.ts

