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