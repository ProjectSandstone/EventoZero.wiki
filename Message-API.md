# MessageHandler
Trata-se de uma classe feita para nutrir as necessidades diversas que teremos para processar mensagens nas configurações. Além de um excelente sistema de substituição, possui um sistema que permite que o admin (ou você) use mensagens como lista ou como linha única em mensagens.yml.

```java
// Localização da Classe
import br.com.blackhubos.eventozero.handlers.MessageHandler
```

#### Utilizando

```java
Player player = Bukkit.getPlayer("nome"); // Obtendo jogador desejado
MessageHandler.EVENTO_ENTROU.sendMessage(player, "evento : Spleef", "jogadores : 14", ...);
// Note os : nas substituições (antes = KEY, depois = VALOR)
// {evento} seria substituído por Spleef e {jogadores} por 14.
```
  
Note que na configuração, poderia ser:  
  
```yml
EVENTO_ENTROU:
  - linha 1... {evento}...{jogadores}
  - linha 2... {evento}...{jogadores}
```
  
Como poderia ser:  
  
```yml
EVENTO_ENTROU: '...{evento}...{jogadores}'
```
  
Ambos os dois métodos podem ser usados, a única coisa que muda, é que no primeiro exemplo, mais de uma linha será mostrada, e no segundo, apenas uma linha. Isto é mais um modo de customização para os administradores dos servidores.