## O que é
O pacote py_texto_classif é uma ferramenta para identificar e extrair assuntos conhecidos em um texto. A ideia surgiu a partir da necessidade de classificar tipos de petições em processos digitais de Execução Fiscal, triando os assuntos semelhantes para dar agilidade na análise destas petições.

## Como surgiu
Com o tempo, depois de vários mutirões para triagem e análise de petições diversas, observamos que a grande maioria delas serviam para pedir ou informar uma única coisa, de forma que poderiam ser separada por assuntos, que apenas uma pequena parte das petições demandavam a necessidade de alguém ler "com calma" antes de enviar a petição para apreciação do juiz.
A primeira ideia foi definir fragmentos de textos que se aparecessem no texto, na mesma sequência identificaria o assunto, então para concluir o tipo de uma petição duas listas eram passadas no texto:

```python
{91919:
    'titulo':
        'pedido de suspensao por parcelamento',
    'marcas_inicias': (
       'vem requer',
       'vem solicitar',
    ),
    'marcas_finais': (
        'suspensao do processo pelo prazo do parcelamento',
        'suspensao da execucao pelo prazo do parcelamento',
    ),
}
```

A ferramenta era muito simples, se um dos itens de marcas_iniciais fosse encontrado, procurava um dos itens de marcas_finais. O problema era que atendia os casos mais simples, bem padronizados, que felizmente era a maioria, mas não funcionava bem com textos contendo mais assuntos e, conforme as listas de assuntos iam crescendo, a tendência de um entrar em conflito com outro começou a crescer.

## A Solução

A nova estrutura de dados usada na classificação do texto funciona baseada em chaves listas do tipo contem; nao_contem; comeca_com. O sistema avalia primeiramente as listas de exclusão nao_contem, se houver e depois comeca_com e por final contem. As frases de buscas são avaliadas por semelhança e podem ser divididas em fragmentos do tipo e/ou. Um fragmento sempre começa com [( e termina com )]. Um | divide os termos formando uma lista do tipo OU, como por exemplo [(celebrou|firmou)], uma das duas palavras podem aparecer na frase ou [(|er)] que indica que 'er' pode aparecer ou não porque o | está vazio de um lado.
Como a comparação de cada fragmento é feita por semelhança, o sistema ajusta o início do próximo fragmento quando o mesmo é encontrado. Quanto menor sejam os tamanhos do fragmento, mais exatidão no texto é necessário.

Se um fragmento for importante, ou seja, tenha que ser analisado com maior critério, pode ser passado sem | como por exemplo: se o fragmento [(art. 924, II )] for comparado com uma frase que contenha 'art. 924, III ' mesmo com uma grande semelhança entre os termos o sistema não vai trazer o fragmento como encontrado.

```python
{8313:
    'sequencia': 0,
    'titulo': 'Pedido de Suspensao por Parcelamento',
    'contem': (
       'informa que [(celebrou|firmou)] acordo de parcelamento',
       'requer[(|er)] suspensao d[(o|a)] [(processo|execucao)] pelo prazo do parcelamento',
       'informa a executada que optou por efetuar parcelamento do debito',
    ),
    'nao_contem': (
        'nao [(celebrou|firmou)] acordo',
    )
}

```
