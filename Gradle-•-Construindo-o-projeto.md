Caso você esteja querendo contribuir, ou simplesmente construir sua própria versão do EventoZero porém não tenha conhecimento sobre Gradle recomendo que leia este manual.

## Requerimentos
##### Java
[Java](http://java.com/pt_BR/) 
> JDK de preferência e recomendamos a versão 8 do Java. (Você pode preferir uma versão de código aberto: [OpenJDK](http://openjdk.java.net/))

##### Sistema de versionamento
[Git](https://git-scm.com/)

##### Gerenciador de dependências
[Gradle](http://gradle.org/)

##### Ambiente de desenvolvimento
[IntelliJ](https://www.jetbrains.com/idea/) ou [Eclipse](http://www.eclipse.org/home/index.php)

Não ensinarei aos demais ambientes

## Clonando

Primeiro clone o repositório usando o [Git](https://git-scm.com/), caso você esteja no Windows abra o Git Shell e digite os comandos, caso esteja nos sistemas Unix e Unix-Like poderá digitar direto do seu Terminal.

`git clone git@github.com:BlackHubOS/EventoZero.git`

Agora entre no diretório:

`cd EventoZero`

## Obtendo dependências

Digite:
`gradle --refresh-dependencies`
E aguarde o download das dependências.

## Configurando

Agora você precisa configurar seu projeto, se você utiliza Eclipse digite:

`gradle eclipse`

Caso utilize IntelliJ abra-o e procure o build.gradle no diretório do projeto (EventoZero), ele irá importar automaticamente.

## Construindo

Digite:

`gradle`

Após isto ele irá compilar e gerar os arquivos .jar e coloca-los no diretório `repos`

