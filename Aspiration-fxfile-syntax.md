```
'ping'

(Ping the matched IP address.)

/ IP
  [0-9]{1,3}
  [.]
  [0-9]{1,3}
  [.]
  [0-9]{1,3}
  [.]
  [0-9]{1,3}

! ping {}

'edit'

/ ([.a-z]+):([0-9]+)

! vim +{2} {1}

+ log I edited it.

'log'

| cat >> ~/log.txt
```

fx grammar
==========

FX recognizes a wierd language of conditions and actions.

dramatis personae
-----------------

```
 ! " # $ % & ' (
 ) * + , - . / :
 ; < = > ? @ [ \
 ] ^ _ ` { | } ~
 0 1 2 3 4 5 6 7
 8 9 A B C D E F
 G H I J K L M N
 O P Q R S T U V
 W X Y Z a b c d
 e f g h i j k l
 m n o p q r s t
 u v w x y z ETC
```

lexer finite state machine
--------------------------

```
▀	▁	▂	▃	▄	▅	▆	▇	█	▉	▊	▋	▌	▍	▎	▏
▐	░	▒	▓	▔	▕	▖	▗	▘	▙	▚	▛	▜	▝	▞	▟


▛▀▀▀▀▀▀▀▜
▌initial▐
▙▄▄▄▄▄▄▄▟

▛▀▀▀▀▀▀▀▀▜
▌indented▐
▙▄▄▄▄▄▄▄▄▟


```

tokens
------

```
LABEL      = '[a-z][a-z0-9]*'
NAME       = [A-Z][A-Z0-9]*
LINE       = [^#]*
COMMENT    = #[^\n\r]*
NEWLINE    = \n|\r\n
INDENT     = emitted when indentation increases
DEDENT     = emitted when indentation decreases
EOF        = emitted at the end of the file
```

grammar syntax
--------------

```
|   alternation
()  grouping
_?  option (0 or 1 times)
_*  repetition (0 or more times)
_+  repetition (1 or more times)
```

grammar
-------

```
fx        : rule* EOF

rule      : LABEL eol modifier+

eol       : NEWLINE
          | COMMENT NEWLINE

modifier  : pattern
          | command
          | condition

pattern   : '/' NAME LINE
          | '/' NAME eol block

command   : '!' body

condition : '?' body

body      : LINE
          | block

block     : (LINE eol)+
```
