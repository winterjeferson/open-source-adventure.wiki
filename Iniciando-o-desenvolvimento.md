## Dependências

Primeiramente, instale as dependências:
* Node js / NPM: https://nodejs.org/en/
* Gulp JS: https://gulpjs.com/docs/en/getting-started/quick-start
* Editorconfig :https://editorconfig.org/#download

## Recomendações:

* VS Code: https://code.visualstudio.com/

## Estrutura de pastas:
* Pasta **src**: Onde ficam os arquivos abertos e onde devem ser alterados. Deve ser versionada.
* Pasta **docs**: Onde os arquivos são minificados e visualizados após a conclusão do desenvolvimento.

## Estrutura de branchs:
* **master -> dev -> branch local**
* No fechamento do pacote, acontecerá o merge da branch **dev** para a branch **master**,,
* A branch Master/docs/ é o que estará disponível para a visualização no endereço de Github Pages.

## Começando o desenvolvimento:
* Clone a branch **dev**.
* Após a instalação das dependências, abra um terminal na raiz do projeto e execute o comando: **npm install**. Este procedimento é necessário somente na instalação ou atualizações de tasks do **gulp**.
* Após a conclusão, execute no terminal o comando: **gulp**
* Altere os arquivos na pasta **src** de acordo com sua task.
* Monitore no terminal os retornos do **gulp**.
* Ao finalizar a taks, execute o comando **gulp deploy** para minificar os assets.
* Commits e branches devem ter nomenclatura em inglês.
* Após a conclusão, abrir um **Pool Request** para a branch **dev**. 