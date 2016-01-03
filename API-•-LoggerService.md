LoggerService serve para você que gostaria de registrar algo que aconteceu nos logs do EventoZero (lembrando que os logs são salvos em um diretório, em arquivos separados por data).  
  
```java
// Localização da Classe
import br.com.blackhubos.eventozero.EventoZero;
```
#### Usando
É muito simples.
```java
...
EventoZero.getLoggerService().addLog("Oi, este é meu Log adicionado!! =D");
```