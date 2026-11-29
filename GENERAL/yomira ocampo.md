Entradas
pathRuta a la carpeta raíz del repositorio donde se realizarán las operaciones de Git. Por defecto, se utiliza el directorio de trabajo actual ( ). . Si utiliza una carpeta diferente a la predeterminada github.workspacepara su repositorio Git, cámbiela a una subcarpeta.

add-pathspec: Especificadores de ruta adicionales que se pasarán a git add. Estos pueden ser archivos, carpetas, patrones de búsqueda o incluso algunas características avanzadas de Git pathspec como :!ignoreme.txt. Consulta el artículo de CSS-Tricks Git Pathspecs and How to Use Them para obtener información sobre los aspectos más destacados de Git pathspecs. Si no se especifica esta entrada, git add --allse utilizará en su lugar. Especificar .tiene un comportamiento ligeramente diferente al de --all.

add-force: Indica si se debe usar o no la --forcebandera al realizar la git addoperación. Úsela si realmente desea agregar algo pero está en su .gitignore. Esto puede ser útil si alguna vez necesita confirmar artefactos de compilación en Git que normalmente son ignorados por su .gitignore. El valor predeterminado es false.

commit-author: Una Name Here <emailhere@example.org>cadena de nombre y correo electrónico del autor de AiO. Esta es una alternativa abreviada a la opción independiente 'commit-author-name' y commit-author-emailotras opciones disponibles. Por defecto, es @github-actions[bot] . Puedes establecerlo en el valor especial github-actionspara usar al usuario @github-actions[bot] como autor, o en el mevalor especial para usar al github.actorusuario actual como autor. Ten en cuenta que esto es diferente de commit-committer. El autor de un commit es quien lo escribió y el committer es quien lo confirmó en Git. Se recomienda dejar esto como valor predeterminado.

commit-author-name: El nombre del autor que se asociará con la confirmación. Debe dejarse sin especificar si commit-authorse especifica.

commit-author-email: La dirección de correo electrónico del autor que se asociará con la confirmación. Debe dejarse sin especificar si commit-authorse especifica.
