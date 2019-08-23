Proposed: https://github.com/triplea-game/triplea/issues/4986


Essentially the RMI call would be replaced with a universal entry-point that would look something like this:
```
universalRemoteDelegate.sendMessage(payload), where payload would be structured roughly as follows:

- module: remoteMethods
  method: methodName
  args:
       firstArgName: "argValue"
       secondArgName: "argValue2"
  from: nodeId
  gameId:  gameUuid 
```
Then the client side would then have a lookup table that would likely be a couple of switch statements, eg:
```
class UniversalDelegate {

    void receiveMessage(String yaml) {
        String module = yaml.readModule();
        switch(module) {
             case(remoteMethods):
                     remoteMethods.handle(yaml);
                     break;
             case(BattleDelegates):
                 :
             case(PlayerDelegates):
                 :
             case(ChatDelegates):
                 :
             case(GameDelegate):
                 :
             case(SoundDelegate):
                 :
        }
    }
}

class RemoteMethods {
   void handleMethod(String yaml) {
        String methodName = yaml.getMethod();
        switch(methodName) {
              case methodA:
                       this.methodA(
                            yaml.getArgs().get("firstArgName"), 
                           yaml.getArgs().get("secondArgName");
        }

   }
}
```


### Benefits and motivation

    much compatibility concerns drop away and are more obvious. It's unclear which of many methods today are invoked by RMI, there can be surprises. With the above the RMI is reduced to essentially a single method that then interprets the String payload and goes on to call the right method.
    Network calls become very clear, you can trace the code back to the network handling code and then know it'll be invoked over network.
    String payload allows for greater compatibility. Today swapping method ordering, changing names, or adding a RMI method means the game can crash when communicating with a different version. With the explicit handling we could have a client warn the user that an unsupported feature is being used or wire in legacy handling or simply have the game intelligently warn that an unsupported game feature is in use.
    We might be able to drop state from the server and have a pure relay server for the bots. If a server can avoid maintaining a game data object and just relays network messages, then we can potentially have bots just be a relay of the network commands. If we can do that, the memory footprint of a bot dramatically drops and the bot instances become network bound instead of memory bound. With luck we could then use one bot instance to handle many games.
