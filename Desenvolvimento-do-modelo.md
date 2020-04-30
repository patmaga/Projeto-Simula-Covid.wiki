## O objetivo é que haja um desenvolvimento contínuo do código em diálogo com a evolução das análises e discussões do grupo de pesquisa. 

### Artigos que mostram as consequências de sair antes da hora

https://www.medrxiv.org/content/10.1101/2020.04.03.20052084v1.full.pdf+html

### Ensaio sobre saída usando o nosso Simulador MD Corona

[documento word](https://github.com/patmaga/Projeto-Simula-Covid/blob/master/Ensaios%20sobre%20o%20modelo_MD%20corona.docx)

#### Ideias a serem implementadas no simulador

O modelo pode ser aprimorado com a incorporação de novos fatores, como proporção de infecções leves/severas. Dinâmicas mais complexas podem ser introduzidas, permitindo variar o percentual de adesão ao confinamento ao longo do tempo ou simulando diferentes cenários de início/encerramento de políticas de quarentena.

*  incorporar os parâmetros de forma dinâmica para que possam ser modificados durante a simulação e possivelmente novas variáveis complexas (número de leitos, revisão de mortes, etc). 

* alternativa: criar um if a condição de queda de número de infectados para alterar o confinamento. (não ideal, mt estático). 

* chegar a definição de "chance" na epidemiologia. Ao que parece a definição é: 
Chance = % de ter/ % não ter; 
 Eles tb usam Razao de chance. Que seria a chance em dois cenários diferentes.(tipo fumante over Nao fumante)

* chance de recuperação pode ser função do numero de infectados (quanto mas infectados menor a chance de ter tratamento adequado) e da condição do indivíduo (proximo ponto). No futuro pode ser função também da capacidade do sistema de saúde. 
Mas isso num sistema calibrado (URGENTE). 

* Reclassificar as turtles em diferentes condições de saúde e idade. 10% da população é vulnerável (doenças pré existente - como definir esse numero?). Essa função da condição do indivíduo leva em conta se é vulnerável e qual a idade. Isso vira um cociente que peso na chance de recuperação. 

* Maria - Fazer uma simulação com recorte social:
com turtles de cores diferentes para representar diferença de gênero e cor.
Podemos colocar funções diferentes para dar pesos a chance de recuperação dependendo da cor/genero.
Ao que parece morre mais homens (checar isso e em qual proporção).

*  E eu acho que não faz sentido mt morrer de velhice…. Talvez tirar essa possibilidade. (discutir)

## Lista de Modelos de simulação SIR/SEIR e Multiagente 
Os modelos estão organizados nesse google docs [link](https://docs.google.com/document/d/1h_NNmCfActMBE41Shpei64i8KPfBXwrsn1GOYhfvAd8/edit)
A proposta atual é estudar os modelos e produzir material de comparação.




