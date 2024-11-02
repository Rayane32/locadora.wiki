
# Documentação Técnica

Branch principal: **main**

1 - Criar branch de trabalho a partir da **main**:

* `git checkout -b feature/nome-modulo`

ex:  `feature/modulo-cliente`

2 - Após finalizar o ajustes é necessário salvar as alterações e dar um push em sua branch de trabalho:

* No terminal de sua branch:

`git add .`

`git commit -m "feature: Função Criar clientes"`

**SEMPRE ATUALIZAR A BRANCH COM OS DADOS DA MAIN ANTES DO PUSH.**

`git pull origin main`

--> resolva os conflitos

`git push`

3 - Criar um merge para ******main******.