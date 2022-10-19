# Programas de cadastro

Um programa de cadastro é utilizado para armazenar as entidades do sistema, como [produtos](B06), [unidades de medida](B03), etc.

## Modo de pesquisa

Ao iniciar um cadastro, ele é apresentado em modo de pesquisa. Qualquer um dos seus campos podem ser utilizados para pesquisar por registros existentes.

![image](https://user-images.githubusercontent.com/1282312/196560493-0e19f7b1-8532-4153-90aa-b494c47c69ac.png)

Os filtros informados não são "limpos" ao menos que uma nova instância do programa seja aberta.

Por padrão, os campos de texto, filtram dados que contenham o texto em qualquer posição no campo correspondente. Exemplo: Ao pesquisar por "ABE", são resultados válidos "**ABE**LHA", "C**ABE**CEIRA", "C**ABE**".

Caso haja a necessidade de pesquisa um texo que inicie ou termine especificamente em um texto, é necessário utilizar caracteres especiais. Exemplos:
- ABE% = Incia em "ABE";
- %ABE = Termina em "ABE";
- %ABE% = Possui "ABE" em qualquer posição (padrão).

## Modo de lista

Ao pressionar o botão "Listar (F6)", serão exibidos todos os registros que correspondam com os critérios filtrados:

![image](https://user-images.githubusercontent.com/1282312/196560645-9bdf0823-2849-454f-8ead-e61a7b369b75.png)

A listagem permite:
- Filtrar / Ordenar os dados a partir dos cabeçalhos das colunas (semelhante ao auto-filtro do Excel);
- Atualizar os dados, realizando uma nova consulta, pressionando o botão "Atualizar", localizado no canto superior direito do programa;
- Exportar os dados para um arquivo csv (que pode ser aberto no excel);
- Selecionar um registro para edição na mesma janela (padrão);
- Selecionar um registro para edição em uma nova janela (clicando com o botão direito do mouse e selecionando a opção correspondente);
- Selecionar vários registros para edição. Para isto basta selecionar os registros segurando ctrl, shift, ou através do mouse e pressionar enter.

## Modo de visualização

Ao selecionar um registro existente, este o programa o exibe em modo de visualização.

![image](https://user-images.githubusercontent.com/1282312/196561504-4bf68b43-45e2-442c-a5df-4d00628e2f9c.png)

As ações possíveis em modo de visualização são:
- Editar. Para isto basta alterar qualquer campo. Imediatamente o programa passará para o estado de edição:
- Excluir, desde que o registro não tenha sido utilizado. Neste caso, o sistema exibirá um erro. 

## Modo de edição

![image](https://user-images.githubusercontent.com/1282312/196561937-9db2ddc4-27d9-4ffa-b70c-073b2cc1951d.png)

As ações possíveis neste estado são:
- Salvar as alterações;
- Cancelar, carregando o registro novamente e descartando quaisquer alterações realizadas.

Caso algum outro usuário altere o registro após ele ser visualizado, o salvamento não será possível e ocorrerá um erro de "registro alterado por outro usuário". Neste caso, as alterações devem ser canceladas (para recarregar o registro) e realizadas novamente.

Tanto em modo de visualização, quanto edição, é possível visualizar a data/hora, bem como o usuário que realizou as útimas alterações, pressionando o botão "i", no canto superior direito do programa.

## Novo registro

Para inserir um novo registro basta pressionar o botão "Novo", informar os dados e salvar.