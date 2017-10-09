Documentamos a padronização e as particularidades dos módulos no Wordpress nesta planilha do [Google Docs] (https://docs.google.com/a/a2comunicacao.com.br/spreadsheet/ccc?key=0AjBA5ci1JEJFdFdnbkVRUG51UGpvcC1ZTWFkbmtldWc#gid=0).

## Módulos
Os módulos deverão ser criados respeitando a seguinte estrutura:

(número da categoria do módulo).(número do módulo).(título-categoria-do-módulo)_(título-do-modulo-sem-espacos) --> 1.04.categoria_exemplo-de-modulo 


## Classes dos módulos

* todas as classes devem ser em inglês;
* as palavras em nome de classe são separadas por traço simples `-`;
* a classe do container do módulo (primeiro elemento) segue o padrão: `class="site-[nome do módulo]"`;
* o uso do ID deve ser ponderado, usado somente quando necessário para manuseio do elemento via script e não para formtação CSS;
* o ID deve ser único e descritivo;
* todos os itens de lista `<li>` devem ter uma classe comum com o seguinte padrão: `class="[referência ao elemento container]-item"`;
* em módulos que há itens que variam de estado (ex. menu, abas) o item ativo é definido pela classe  `active` ou `current`;



