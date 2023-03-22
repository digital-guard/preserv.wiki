(Editar depois.)

No inicio do processo a sequencia de bits de um item é:

`error_mask=0000000000000`

Dá direita para esquerda, um bit igual a 1 representa:

* Item não intersecta a geometria da jurisdição;
* Item não tem geometria válida;
* Item não tem geometria simples;
* Item tem geometria vazia;
* Item tem área ou comprimeto menor que 5 ou 2, respectivamente;
* Item tem geometria nula;
* Item tem geometria com tipo diferente do estabelecido para o layer em feature_type;
* Item duplicado. Dois items são duplicados se seus geohash de tamanho 9 são iguais;
* Item com geometria não fechada (em se tratando de polígonos);
* Item com geometria muito grande. Atualmente, se área ou comprimento exceder 2147483647;
* Os 2 bits mais à esquerda estão reservados para eventuais usos futuros e, por hora, são sempre zero.