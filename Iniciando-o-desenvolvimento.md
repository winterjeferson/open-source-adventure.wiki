## Dependências

Primeiramente, instale as dependências:
* Node js / NPM: https://nodejs.org/en/
* Gulp JS: https://gulpjs.com/docs/en/getting-started/quick-start
* Editorconfig :https://editorconfig.org/#download

## Recomendações:

* VS Code: https://code.visualstudio.com/

## Estrutura de pastas:
* Pasta **development**: Onde ficam os arquivos abertos e onde devem ser alterados. Conhecida como **SRC** em muitos projetos. Deve ser versionada.
* Pasta **homologation**: Onde os arquivos em desenvolvimento são exibidos no navegador. Não deve ser versionada.
* Pasta **production**: Onde os arquivos são minificados após a conclusão do desenvolvimento. Conhecida como **DIST** em muitos projetos. Não deve ser versionada.

## Estrutura de repositórios:
* **Master > patch-XX-XX-XX**
* Deve ser clonado o repositório relativo ao patch atual. 
* O repositório Master é o que estará disponível para a visualização no endereço de Github Pages.

## Começando o desenvolvimento:
* Clone a branch referente ao patch atual do projeto (**patch-XX-XX-XX**).
* Após a instalação das dependências, abra um terminal na pasta **development/gulp** e execute o comando: **npm install**. Este procedimento é necessário somente na instalação ou atualizações de tasks do **Gulp**.
* Após a conclusão, abra um terminal na pasta **development/gulp** e execute o comando: **gulp**
* Altere os arquivos na pasta **development** de acordo com sua task.
* Monitore no terminal os retornos do **Gulp**.
* Commits e pushs devem ser feitos somente na pasta **development**.
* Após a conclusão, abrir um **Pool Request** para a branch **patch-XX-XX-XX**. 