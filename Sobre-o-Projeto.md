## O que é
O pacote py_texto_classif é uma ferramenta para identificar e extrair assuntos conhecidos em um texto. A ideia surgiu a partir da necessidade de classificar tipos de petições em processos digitais de Execução Fiscal, triando os assuntos semelhantes para dar agilidade na análise destas petições.

Aa classificação do texto funciona baseada em chaves listas do tipo contem; nao_contem; comeca_com. O sistema avalia primeiramente as listas de exclusão nao_contem, se houver e depois comeca_com e por final contem. As frases de buscas são avaliadas por semelhança e podem ser divididas em fragmentos do tipo e/ou. Um fragmento sempre começa com **[(** e termina com **)]**. Um | divide os termos formando uma lista do tipo OU, como por exemplo **[(celebrou|firmou)]**, uma das duas palavras podem aparecer na frase ou **[(|er)]** que indica que 'er' pode aparecer ou não porque o | está vazio de um lado.

Como a comparação de cada fragmento é feita por semelhança, o sistema ajusta o início do próximo fragmento a partir do último encontrado.

Se um fragmento for importante, ou seja, tenha que ser analisado com maior critério, pode ser passado sem **|** como por exemplo: se **[(art. 924, II )]** for comparado com uma frase que contenha '**art. 924, III **' mesmo com uma grande semelhança entre os termos o sistema não vai retornar que o fragmento não foi encontrado.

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
Uma limitação deste sistema é que a primeira palavra da frase precisa estar no texto sem erros de digitação, pois ela é usada para percorrer o texto em busca dos outros fragmentos da frase. O sistema faz a análise até a frase ser encontrada ou enquanto a primeira palavra esteja sendo encontrada.