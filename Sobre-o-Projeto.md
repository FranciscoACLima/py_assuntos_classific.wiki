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

A nova estrutura de dados usada na classificação do texto funciona baseada em chaves listas do tipo contem; nao_contem; comeca_com. O sistema avalia primeiramente as listas de exclusão nao_contem:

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
