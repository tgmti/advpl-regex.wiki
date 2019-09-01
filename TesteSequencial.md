# Introdução

Este artigo tem como objetivo listar as testes de regexps para serem efetuados a fim de verificar se, a cada modificação, todas as funcionalidades continuam ok.

Para facilitar os testes, é necessário listar também o resultado esperado

Detalhes
TEXTO: `amorzinho, te amo mucho mucho para sempre`

REGEXPS: 
``` 
([maeto]+).([mucho]+)

([ma eto]+) (( {0,1}[mucho]+))

([ma eto]+) (( {0,1}[mucho]+)+)

([ma eto]+)(( [mucho]+)+)

([ma eto]+)(( [mucho]+)+) para sempre 
```

TEXTO: `thiagothiagothiago`

REGEXPS: 
``` 
(thiago)+\1

(thiago)+\1?

(thiago){2}\1 
```

TEXTO: `teste teste@gmail.com teste2 teste2@totvs.com.br`

REGEXPS: `[\w-\._\+%]+@(?:[\w-]+\.)+[\w]{2,6}`

TEXTO: `ip1: 192.168.0.1 ip2: 192.36.0.2`

REGEXPS: `(?:([2](?:[0-4][0-9]|[5][0-5])|[0-1]?[0-9]?[0-9])[.]){3}(?:([2](?:[0-4][0-9]|[5][0-5])|[0-1]?[0-9]?[0-9]))`

TEXTO: `lin1col1,lin1col2,lin1col3 lin2col1,lin2col2,lin2col3 "linha3""col1",lin3col2,lin3col3`

REGEXPS: `(?:("(?:[^"]|"")+"|[^",\n\r]++)[,\n\r]?)+`

TEXTO: `1 + 1 = 2`

REGEXPS: 
```
\d+\s*[+-/.]\s\d+(\s*=\s*\d+)?

\d+\s*[+-/.]\s\d+((\s*=\s*\d+))? 
```
